# Informe técnico de auditoría: seguridad criptográfica SSL/TLS

Evaluación comparativa de Metasploitable2 y VIP Fundación (Cloudflare Pages)

Autor: Luis Felipe Vizcaíno  |  Fecha de cierre: 11 de diciembre de 2026

## Resumen ejecutivo

Se realizó una auditoría de la protección de datos en tránsito en un laboratorio autorizado y en la landing page propia VIP Fundación. Se combinaron negociación manual de TLS, enumeración activa de protocolos y suites, análisis de certificados, correlación entre servicios y captura de tráfico. Los resultados evidencian una configuración obsoleta en Metasploitable2 y una configuración criptográfica moderna en el perímetro HTTPS de Cloudflare.

| **Objetivo**        | **Resultado principal**                                                                |
| ------------------- | -------------------------------------------------------------------------------------- |
| SMTP / 25           | SSL 2.0, SSL 3.0 y TLS 1.0; suites EXPORT y anónimas; certificado inválido.            |
| PostgreSQL / 5432   | SSL 3.0 y TLS 1.0; RSA estático; mismo certificado de SMTP; alerta CCS contradictoria. |
| FTP / 21            | AUTH TLS rechazado antes del inicio de sesión; FTPS explícito no anunciado.            |
| DVWA / 80           | Credenciales e identificador de sesión visibles en HTTP sin cifrado.                   |
| VIP Fundación / 443 | TLS 1.2 y 1.3; 96/100, A+ experimental; HSTS ausente en la respuesta examinada.        |

## Objetivo y alcance

Identificar configuraciones criptográficas débiles, comprobar su existencia, diferenciar alertas de explotación demostrada y proponer mitigaciones. Objetivos: 192.168.18.147 (VM Metasploitable2, red de laboratorio) y vip-fundacion.pages.dev (HTTPS público propio, dos IPv4 de borde). No se evaluaron otros clientes de Cloudflare, IPv6, el origen interno, ni todos los recursos o rutas de la aplicación.

Las pruebas fueron de diagnóstico y enumeración; no se ejecutaron exploits criptográficos, ataques MITM ni pruebas de denegación de servicio. Se usaron credenciales de laboratorio y se omiten los valores de sesión y secretos de TLS. Las prioridades son orientativas, no puntuaciones CVSS.

## 1. Metodología y herramientas

El procedimiento siguió la secuencia descubrimiento → negociación manual → escaneo automatizado → corroboración → análisis contextual → remediación propuesta. Se utilizó Kali Linux y, para la captura de HTTP, el equipo anfitrión Windows.

| **Herramienta**                | **Técnica aplicada y utilidad**                                                                                                             |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Nmap 7.99                      | Descubrimiento TCP y detección de servicio; NSE ssl-cert y ssl-enum-ciphers para contrastar certificados, suites y compresión.              |
| OpenSSL 3.6.2 (Kali)           | s_client para negociación TLS/STARTTLS; selección de protocolos y suites; ciphers para inspeccionar capacidades locales; x509 para huellas. |
| testssl.sh 3.2.4               | Escaneo activo amplio por sockets y OpenSSL; pruebas de vulnerabilidades, preferencias, certificado y simulaciones de clientes.             |
| SSLyze (versión no registrada) | Enumeración activa y verificación selectiva de CCS; análisis de confianza y perfil Mozilla intermediate.                                    |
| Wireshark                      | Captura del handshake SMTP y lectura de HTTP sin claves de descifrado.                                                                      |
| Netcat y curl                  | Comandos FTP sin autenticación; inspección de redirecciones y cabeceras HTTP/HTTPS.                                                         |
| Burp Suite y DevTools          | Inspección de solicitudes, cookies, contenido mixto y datos de formularios.                                                                 |

### Registro de evidencias y criterio de clasificación

Confirmado: respuesta directa del servicio, negociación exitosa, atributo de certificado o captura de red. Detectado por escáner: resultado positivo de una prueba activa o inferencia basada en configuración, sin explotación completa. Potencial: condiciones parciales, dependientes del cliente, la aplicación o la implementación. Inconcluso: resultados incompatibles o comprobación no disponible.

La evidencia proviene de las salidas de terminal aportadas durante el bloque, del registro de testssl.sh de Cloudflare del 10/12/2026 y de las observaciones del estudiante en Burp, Wireshark y DevTools. No se conservaron archivos PCAP ni capturas de pantalla para adjuntar; el informe reproduce extractos y observaciones, no imágenes simuladas.

### Descubrimiento inicial

```bash
nmap -sV -p 80,443,8443 192.168.18.147
nmap -sV -p 21,25,110,143,443,465,587,636,990,993,995,3389,5432,8080,8180,8443 192.168.18.147
```

Se identificaron Apache HTTP en 80, vsftpd 2.3.4 en 21, Postfix en 25 y PostgreSQL 8.3.0–8.3.7 en 5432; 8180 abierto sin identificación concluyente en ese escaneo. Los puertos 443 y 8443 estaban cerrados en la VM.

## 2. Comandos de auditoría manual

Los comandos siguientes son sondas de diagnóstico ejecutadas o utilizadas en la práctica, no payloads de explotación. El análisis se restringe a los objetivos autorizados.

### SMTP: versiones y suites

```bash
openssl s_client -connect 192.168.18.147:25 -starttls smtp -showcerts
openssl s_client -connect 192.168.18.147:25 -starttls smtp -tls1_2 -brief
openssl s_client -connect 192.168.18.147:25 -starttls smtp -tls1_1 -brief
openssl s_client -connect 192.168.18.147:25 -starttls smtp -tls1_3 -brief
openssl s_client -connect 192.168.18.147:25 -starttls smtp -tls1 -cipher 'AES256-SHA' -brief
openssl s_client -connect 192.168.18.147:25 -starttls smtp -tls1 -cipher 'DHE-RSA-AES256-SHA' -brief
```

TLS 1.0 negoció DHE-RSA-AES256-SHA y AES256-SHA (RSA estático). TLS 1.1 y 1.2 devolvieron unsupported protocol; TLS 1.3, unexpected eof while reading. Los fallos por sí solos no prueban ausencia de soporte; se corroboraron con testssl.sh.

### Inventario local de suites de OpenSSL

```bash
openssl ciphers -v 'AES256-SHA'
openssl ciphers -v -stdname -ciphersuites '' 'AES256-SHA'
openssl ciphers -v -stdname -ciphersuites '' 'DES-CBC3-SHA'
```

AES256-SHA equivale a TLS_RSA_WITH_AES_256_CBC_SHA. La consulta de 3DES devolvió no cipher match: limitación del cliente, no del servidor. El escaneo posterior confirmó 3DES en la VM.

### PostgreSQL y comparación de huellas

```bash
openssl s_client -connect 192.168.18.147:5432 -starttls postgres -brief
openssl s_client -connect 192.168.18.147:5432 -starttls postgres </dev/null 2>/dev/null | openssl x509 -noout -fingerprint -sha256
```

PostgreSQL negoció TLS 1.0 / DHE-RSA-AES256-SHA. La huella SHA-256 coincidió con la de SMTP.

### FTP y HTTPS moderno

```bash
openssl s_client -connect 192.168.18.147:21 -starttls ftp -brief
nc -nv 192.168.18.147 21
# En la sesión FTP: AUTH tls, AUTH TLS y FEAT
openssl s_client -connect vip-fundacion.pages.dev:443 -servername vip-fundacion.pages.dev -verify_hostname vip-fundacion.pages.dev -brief
```

FTP: wrong version number; AUTH TLS devolvió 530 y FEAT no anunció TLS. HTTPS: TLS 1.3, TLS_AES_256_GCM_SHA384, firma ECDSA P-256, verificación OK y grupo X25519MLKEM768.

## 3. Escaneos automatizados y evidencia de red

### testssl.sh: cobertura amplia y prueba puntual

```bash
testssl --starttls smtp 192.168.18.147:25
testssl --starttls postgres 192.168.18.147:5432
testssl --ccs --starttls postgres 192.168.18.147:5432
testssl vip-fundacion.pages.dev:443
```

Se escanearon protocolos, suites, parámetros de claves, certificados, compresión y vulnerabilidades conocidas. La prueba --ccs aisló CVE-2014-0224. Se propuso también el comando selectivo testssl -p -P -t postgres 192.168.18.147:5432, pero no hay salida registrada de esa variante.

### SSLyze y Nmap NSE: corroboración

```bash
sslyze --starttls postgres 192.168.18.147:5432
sslyze --openssl_ccs --starttls postgres 192.168.18.147:5432
nmap -sV -p 5432 --script ssl-enum-ciphers,ssl-cert 192.168.18.147
```

| **Prueba PostgreSQL** | **Tiempo informado** | **Cobertura observada**                                           |
| --------------------- | -------------------- | ----------------------------------------------------------------- |
| testssl.sh completo   | 117 s                | Protocolos, suites, certificado, vulnerabilidades y simulaciones. |
| SSLyze completo       | 89,88 s              | Suites, confianza, vulnerabilidades y política Mozilla.           |
| Nmap NSE              | 18,42 s              | Certificado, protocolos, suites y compresión.                     |

Estos tiempos corresponden a una ejecución por herramienta y a alcances distintos; no permiten inferir superioridad universal de velocidad o precisión.

### Wireshark: handshake y datos sensibles

```text
ip.addr == 192.168.18.147 && tcp.port == 25
tls.handshake.type == 1   # ClientHello
tls.handshake.type == 2   # ServerHello
tls.handshake.type == 12  # ServerKeyExchange
tls.handshake.type == 16  # ClientKeyExchange
tls.record.content_type == 20  # ChangeCipherSpec
ip.addr == 192.168.18.147 && http.request.method == "POST"
```

Se observó TCP, banner SMTP, EHLO, STARTTLS, respuesta 220 y handshake DHE_RSA. Varios mensajes TLS aparecieron agrupados en un segmento TCP. Se identificó el tránsito hacia registros cifrados y, en DVWA, la visibilidad directa de una petición POST HTTP. Los filtros específicos se incluyen como guía de reproducción; no todos tienen una salida individual conservada.

### Cabeceras y navegador

```bash
curl -i http://vip-fundacion.pages.dev
curl -sI https://vip-fundacion.pages.dev/
# DevTools: Network > Disable cache > scheme:http; Console; Application > Cookies
```

## 4. Hallazgos de Metasploitable2

| **Hallazgo / técnica de detección** | **SMTP 25**                                     | **PostgreSQL 5432**    |
| ----------------------------------- | ----------------------------------------------- | ---------------------- |
| Protocolos (negociación activa)     | SSL 2.0, SSL 3.0, TLS 1.0                       | SSL 3.0, TLS 1.0       |
| TLS 1.1–1.3 (enumeración)           | No ofrecidos                                    | No ofrecidos           |
| Suites (testssl, SSLyze, NSE)       | 21 en SSL 3.0 y TLS 1.0; 6 en SSL 2.0           | 7 en SSL 3.0 y TLS 1.0 |
| RSA estático / DH                   | RSA 1024; DH 1024 y EXPORT 512                  | RSA 1024; DH 1024      |
| EXPORT / DH anónimo                 | Admitidos                                       | No detectados          |
| RC4 / 3DES / CBC                    | Admitidos                                       | Admitidos              |
| Compresión TLS                      | Detectada                                       | DEFLATE confirmado     |
| Certificado X.509                   | Autofirmado, SHA-1, RSA 1024, sin SAN, expirado | Idéntico al de SMTP    |

El certificado es válido temporalmente solo entre el 17/03/2010 y el 16/04/2010, CN ubuntu804-base.localdomain. No coincide con la IP utilizada. La calificación experimental de testssl fue T (0/100) en ambos servicios. Nmap calificó F las suites de PostgreSQL; SSLyze encontró nueve incumplimientos del perfil Mozilla intermediate.

### Vulnerabilidades asociadas a configuraciones detectadas

| **Hallazgo**    | **SMTP**                | **PostgreSQL**          | **Fundamento / límite**                                  |
| --------------- | ----------------------- | ----------------------- | -------------------------------------------------------- |
| DROWN           | Detectado               | Riesgo cruzado          | SSL 2.0 en SMTP y clave compartida.                      |
| FREAK           | Detectado               | No detectado            | RSA EXPORT en SMTP.                                      |
| LOGJAM          | Detectado               | Detectado\*             | DH EXPORT en SMTP; grupos comunes de 1024 bits en ambos. |
| POODLE / BEAST  | Detectados              | Detectados              | SSL 3.0/CBC y TLS 1.0/CBC; explotación contextual.       |
| SWEET32 / RC4   | Detectados              | Detectados              | 3DES (bloques 64 bits) y RC4.                            |
| CRIME / LUCKY13 | Condicional / potencial | Condicional / potencial | Compresión TLS y CBC; sin explotación.                   |
| CCS Injection   | No detectado            | Contradictorio          | Ver sección 5.                                           |

\*LOGJAM en PostgreSQL: alerta experimental por grupo SKIP común de 1024 bits, sin DH EXPORT. Heartbleed y ROBOT no fueron detectados; renegociación iniciada por cliente y ausencia de TLS_FALLBACK_SCSV se observaron en ambos. No se ejecutaron pruebas DoS; ausencia de EMS observada por SSLyze en PostgreSQL.

## 5. Correlación de riesgos y falso positivo

### DROWN: un hallazgo entre servicios

La técnica consistió en correlacionar huellas de certificados y suites aceptadas en puertos distintos. testssl.sh detectó SSL 2.0 y DROWN en SMTP, pero informó que PostgreSQL no era vulnerable directamente en su puerto. OpenSSL x509 y Nmap corroboraron la misma huella SHA-256:

```text
E7:A7:FA:0D:63:E4:57:C7:C4:A5:9B:38:B7:08:49:C6:
A7:0B:DA:6F:83:0C:7A:F1:E3:2D:EE:43:6D:E8:13:CC
```

Ambos servicios ofrecen RSA estático y presentan el mismo certificado, evidencia sólida de reutilización del par RSA. PostgreSQL puede quedar expuesto a DROWN a través del servicio SMTP aunque no admita SSL 2.0. Se documenta el riesgo cruzado, no el descifrado de ninguna sesión. El ataque requiere condiciones específicas [2, 3].

### CCS Injection (CVE-2014-0224): investigación

| **Evidencia**                     | **Resultado**                                                                |
| --------------------------------- | ---------------------------------------------------------------------------- |
| testssl.sh (completo y --ccs)     | VULNERABLE (NOT ok) en PostgreSQL.                                           |
| SSLyze (completo y --openssl_ccs) | OK - Not vulnerable to OpenSSL CCS injection.                                |
| Inspección local                  | OpenSSL 0.9.8g; PostgreSQL vinculado a libssl.so.0.9.8 y libcrypto.so.0.9.8. |

```bash
openssl version -a
dpkg -l | grep -E 'openssl|libssl'
ldd /usr/lib/postgresql/8.3/bin/postgres | grep -E 'ssl|crypto'
```

La documentación original de OpenSSL de junio de 2014 establece que el ataque requiere cliente y servidor vulnerables; como servidores, se conocían afectadas las ramas 1.0.1 y 1.0.2-beta1 [1]. La rama 0.9.8 observada favorece la interpretación de SSLyze para el rol de servidor. La inspección de dependencias no acredita por sí sola el parche exacto ni la biblioteca cargada en memoria por el proceso activo.

Clasificación: probable falso positivo de testssl.sh respecto a la explotabilidad de PostgreSQL como servidor. No se confirmó definitivamente la causa de la discrepancia ni se reprodujo el ataque. No debe figurar como CVE explotable confirmada. Sí se mantiene el hallazgo independiente de biblioteca criptográfica obsoleta.

### Lección de auditoría

Repetir una prueba confirma reproducibilidad, no exactitud. Ante contradicciones, se debe contrastar con otra herramienta, documentación primaria y evidencia del componente realmente utilizado; si falta evidencia, conservar el estado de incertidumbre.

## 6. Protección de datos en tránsito

### FTP y DVWA: exposición de texto plano

FTP respondió 530 Please login with USER and PASS a AUTH TLS, mientras que FEAT no anunció AUTH TLS, PBSZ ni PROT. La técnica fue negociación manual y enumeración de extensiones sin credenciales. Se confirmó que no se ofreció FTPS explícito antes de autenticarse; no se capturó una transferencia FTP ni se probaron otros modos de FTPS.

En DVWA, mediante Burp Suite se inspeccionó POST /dvwa/login.php HTTP/1.1 y, después, Wireshark permitió observar el formulario en la red del laboratorio por el puerto 80. Esta segunda técnica confirmó que los datos eran legibles sin claves TLS: no hubo descifrado porque no existía cifrado. Hallazgo confirmado: CWE-319 [7].

```http
POST /dvwa/login.php HTTP/1.1
Host: 192.168.18.147
Content-Type: application/x-www-form-urlencoded
Cookie: security=high; PHPSESSID=[REDACTADO]

username=administrator&password=[REDACTADO]&Login=Login
```

Impacto: un observador con acceso al tráfico podría leer credenciales y el identificador de sesión; la captura no demuestra secuestro de sesión ni acceso no autorizado. El envío del identificador por HTTP prueba que no estaba protegido por TLS en esa solicitud, pero no sustituye la inspección de Set-Cookie para otros atributos.

### VIP Fundación: resultados de la configuración HTTPS

| **Control**         | **Evidencia y clasificación**                                                                         |
| ------------------- | ----------------------------------------------------------------------------------------------------- |
| Protocolos y suites | TLS 1.2/1.3; AEAD con ECDHE y X25519MLKEM768 disponible; 4 suites CBC en TLS 1.2.                     |
| Certificado         | ECDSA P-256, SHA-256, SAN correcto, cadena válida; expiración 04/02/2027.                             |
| Redirección HTTP    | 301 con Location HTTPS; petición inicial HTTP sí llega al servidor.                                   |
| HSTS                | Cabecera ausente en /, corroborada con curl. No se comprobó precarga o herencia del dominio superior. |
| Mixed Content       | No observado al recargar y filtrar scheme:http; sin alertas relevantes en Console.                    |
| Cookies             | No observadas en el dominio propio durante la navegación; cookies de Google no atribuibles al sitio.  |
| LUCKY13 / BREACH    | Potenciales: CBC y compresión HTTP br/gzip; no se confirmó ataque ni secretos reflejados.             |

El 10/12/2026 ambos IPv4 de borde (172.66.45.34 y 172.66.46.222) obtuvieron A+ y 96/100 en testssl. El resultado es experimental y no evalúa toda la aplicación. No se verificó la renovación efectiva del certificado ni se realizaron cambios de configuración.

## 7. Remediación y verificación posterior

| **Prioridad orientativa** | **Medida recomendada y criterio de aceptación**                                                                                                                                                                                            |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Muy alta · laboratorio    | Retirar SSL 2.0, SSL 3.0, TLS 1.0/1.1, EXPORT, ADH, DES, 3DES, RC4 y RSA estático. Actualizar sistema, Postfix, PostgreSQL y OpenSSL a versiones mantenidas. Retest: solo TLS 1.2/1.3 y suites AEAD con intercambio efímero.               |
| Alta · identidad          | Emitir certificados confiables, con SAN correcto, RSA ≥2048 o ECDSA adecuada; separar claves entre servicios. Retest: validación exitosa y huellas/claves distintas cuando corresponda.                                                    |
| Alta · HTTP/FTP           | Proteger credenciales con HTTPS; usar SFTP o FTPS con TLS obligatorio cuando proceda. Cookies de sesión Secure, HttpOnly y SameSite según contexto. Retest: ausencia de credenciales legibles en tráfico de prueba.                        |
| Media · endurecimiento    | Deshabilitar compresión TLS y limitar renegociaciones; exigir TLS y autenticación del servidor según el protocolo. Para SMTP entre servidores, considerar MTA-STS/DANE según arquitectura, no sustituir automáticamente puerto 25 por 465. |
| Mejora · Cloudflare       | Comprobar HSTS heredado/precarga antes de valorar impacto; configurar cabecera si procede, empezar con max-age prudente y ampliar tras validar subdominios. Priorizar AEAD; retirar CBC si es compatible con la plataforma.                |
| Seguimiento               | Verificar renovación de certificados y políticas TLS; repetir inspección de cabeceras, recursos y cookies en rutas con datos sensibles.                                                                                                    |

Las medidas son propuestas. No se aplicaron ni se ejecutó un retest de remediación. El entorno vulnerable se debe conservar aislado para prácticas, preferiblemente en una red Host-only.

## 8. Conclusiones

testssl.sh fue la herramienta principal para una auditoría amplia, por su cobertura de protocolos antiguos, suites y pruebas de vulnerabilidades. SSLyze complementó esa cobertura con escaneos puntuales, validación de certificados y políticas criptográficas, además de su API de Python. Su discrepancia con testssl permitió investigar CCS Injection; esto no demuestra que SSLyze sea intrínsecamente más preciso en todas las pruebas.

OpenSSL permitió verificar manualmente versiones, suites, identidades y huellas; también es un conjunto de herramientas y bibliotecas para implementar operaciones criptográficas, como generación de claves, cifrado, firmas y certificados. Durante este bloque se utilizó para diagnóstico, no para implementar una solución criptográfica propia. Nmap, Wireshark, Burp, Netcat y curl completaron la evidencia.

Se cumplieron los objetivos de identificación, validación y análisis de riesgos de transporte. La principal conclusión es que un escáner facilita la detección, pero la evaluación profesional exige correlacionar resultados, comprender los protocolos y documentar los límites de las pruebas.

## 9. Fuentes técnicas y trazabilidad

Fuentes externas consultadas el 11/12/2026; las evidencias del laboratorio proceden de las salidas y observaciones registradas por el estudiante. Los enlaces apoyan la interpretación técnica, no sustituyen las pruebas ejecutadas.

[1] OpenSSL. Security Advisory, 5 June 2014 (CCS Injection).

<https://wiki.openssl.org/index.php/SECADV_20140605>

[2] testssl.sh. Manual de uso y limitaciones de los diagnósticos.

<https://testssl.sh/doc/testssl.1.html>

[3] CERT/CC. VU#583776: DROWN y reutilización de claves RSA.

<https://kb.cert.org/vuls/id/583776>

[4] SSLyze. Documentación de la herramienta y API Python.

<https://blog.adqt.fr/sslyze/documentation/>

[5] Nmap. Documentación de ssl-enum-ciphers y ssl-cert.

<https://nmap.org/nsedoc/scripts/ssl-enum-ciphers.html>

[6] OWASP. Transport Layer Security Cheat Sheet.

<https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html>

[7] MITRE. CWE-319: Cleartext Transmission of Sensitive Information.

<https://cwe.mitre.org/data/definitions/319.html>

[8] OWASP. HTTP Strict Transport Security Cheat Sheet.

<https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Strict_Transport_Security_Cheat_Sheet>

[9] Cloudflare Pages. Configuración de cabeceras de respuestas estáticas.

<https://developers.cloudflare.com/pages/configuration/headers/>

[10] OpenSSL. Documentación de comandos y bibliotecas.

<https://docs.openssl.org/>

### Evidencias primarias del ejercicio

E1. Nmap y OpenSSL: descubrimiento, negociación SMTP/PostgreSQL/FTP y HTTPS. E2. testssl.sh: SMTP y PostgreSQL (09/12), CCS selectivo y HTTPS Cloudflare (10/12). E3. SSLyze y Nmap NSE: PostgreSQL (10/12). E4. Inspección local de bibliotecas OpenSSL. E5. curl y DevTools: redirecciones, HSTS, cookies y contenido mixto. E6. Burp Suite y Wireshark: formulario DVWA por HTTP (11/12).
