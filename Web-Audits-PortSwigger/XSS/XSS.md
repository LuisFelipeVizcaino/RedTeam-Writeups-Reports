PortSwigger Web Security Academy — Cross-Site Scripting (XSS) Write-ups
Documentación técnica y análisis de 30 laboratorios de Cross-Site Scripting (XSS) de PortSwigger Web Security Academy, distribuidos en tres niveles de dificultad:
- Apprentice: 9 de 9 resueltos.
- Practitioner: 13 de 16 resueltos.
- Expert: 5 de 5 resueltos.
- Total: 27 de 30 resueltos (90 %).
El objetivo de este repositorio es documentar la metodología de diagnóstico, la identificación de contextos de ejecución, el rastreo de sources y sinks en el DOM, el comportamiento de los parsers HTML y JavaScript, la codificación contextual y el análisis de mecanismos de seguridad como Content Security Policy (CSP) y tokens CSRF.

Se incluyen tanto los laboratorios resueltos como aquellos que fueron estudiados conceptualmente, pero cuya explotación no se completó.

Todas las pruebas se realizaron en entornos educativos autorizados de PortSwigger Web Security Academy.
Índice de navegación
Se conserva la numeración original de PortSwigger para facilitar la comparación con los apuntes. Los laboratorios se agrupan por nivel.
Apprentice
- 1. XSS reflejado en contexto HTML sin nada codificado — Resuelto
- 2. XSS almacenado en contexto HTML sin nada codificado — Resuelto
- 3. DOM XSS en el sumidero document.write usando la fuente location.search — Resuelto
- 4. DOM XSS en el sumidero innerHTML usando la fuente location.search — Resuelto
- 5. DOM XSS en el sumidero de atributos href de jQuery usando la fuente location.search — Resuelto
- 6. DOM XSS en el sumidero selector de jQuery usando un evento hashchange — Resuelto
- 7. XSS reflejado en atributo con corchetes angulares codificados en HTML — Resuelto
- 8. XSS almacenado en atributo href de anchor con comillas dobles codificadas en HTML — Resuelto
- 9. XSS reflejado en una cadena JavaScript con corchetes angulares codificados en HTML — Resuelto
Practitioner
- 10. DOM XSS en el sumidero document.write usando la fuente location.search dentro de un elemento select — Resuelto
- 11. DOM XSS en la expresión AngularJS con corchetes angulares y comillas dobles codificadas en HTML — Resuelto
- 12. DOM XSS reflejado — Resuelto
- 13. DOM XSS almacenado — Resuelto
- 14. XSS reflejado con mayoría de etiquetas y atributos bloqueados — Resuelto
- 15. XSS reflejado con todas las etiquetas bloqueadas excepto las personalizadas — Resuelto
- 16. XSS reflejado con algo de marcado SVG permitido — Resuelto
- 17. XSS reflejado en la etiqueta de enlace canónica — Resuelto
- 18. XSS reflejado en una cadena JavaScript con comilla única y barra inversa escapadas — Resuelto
- 19. XSS reflejado en una cadena JavaScript con corchetes angulares y comillas dobles codificadas en HTML y comillas simples escapadas — Resuelto
- 20. XSS almacenado en el evento onclick con corchetes angulares y comillas dobles codificadas en HTML y comillas simples y barras invertidas escapadas — Resuelto
- 21. XSS reflejado en una plantilla literal con caracteres especiales escapados mediante Unicode — Resuelto
- 22. Explotación de Cross-Site Scripting para robar cookies — No resuelto
- 23. Explotación de Cross-Site Scripting para capturar contraseñas — No resuelto
- 24. Explotación de XSS para eludir las defensas CSRF — Resuelto
- 29. XSS reflejado protegido por CSP estricta con Dangling Markup Injection — No resuelto
Expert
- 25. XSS reflejado con escape del sandbox de AngularJS sin cadenas — Resuelto
- 26. XSS reflejado con escape del sandbox de AngularJS y CSP — Resuelto
- 27. XSS reflejado con manejadores de eventos y atributos href bloqueados — Resuelto
- 28. XSS reflejado en una URL de JavaScript con algunos caracteres bloqueados — Resuelto
- 30. XSS reflejado protegido por Content Security Policy con bypass CSP — Resuelto
- Resumen final de laboratorios
- Conocimientos adquiridos
- Herramientas utilizadas
- Limitaciones y trabajo pendiente
- Conclusiones
- Aviso legal
Nivel Apprentice
<a id="laboratorio-1"></a>
1. XSS reflejado en contexto HTML sin nada codificado
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Parámetro GET search en el buscador principal.
- Diagnóstico: Al enviar caracteres de control HTML (<, >, ", '), se observó en el código fuente de la respuesta HTTP que el valor se refleja literalmente dentro de una etiqueta de encabezado (<h1>0 search results for '...'</h1>) sin aplicar codificación de entidades HTML.
- Causa de la vulnerabilidad: El servidor inserta la entrada del usuario directamente en el cuerpo del documento HTML en contexto de texto o etiqueta sin sanitización ni output encoding.
- Payload:
<script>alert(1)</script>
- Mitigación: Aplicar codificación de salida para contenido HTML.
- Referencia: Laboratorio oficial
<a id="laboratorio-2"></a>
2. XSS almacenado en contexto HTML sin nada codificado
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Campo comment en el formulario de comentarios de las publicaciones del blog.
- Diagnóstico: El comentario enviado se persiste en el backend y se renderiza posteriormente en el HTML de la página para cualquier usuario que visite la entrada, manteniendo intactos los corchetes angulares.
- Causa de la vulnerabilidad: Ausencia de filtrado o codificación contextual al renderizar contenido generado por usuarios dentro de etiquetas <p>.
- Payload:
<img src=x onerror=alert(1)>
- Mitigación: Codificar los comentarios al renderizarlos; si se permite HTML, utilizar un sanitizador mantenido.
- Referencia: Laboratorio oficial
<a id="laboratorio-3"></a>
3. DOM XSS en el sumidero document.write usando la fuente location.search
- Estado: Resuelto según el registro de PortSwigger.
- Source: location.search (parámetro search en la URL).
- Sink: document.write().
- Diagnóstico: Al inspeccionar el código JavaScript del cliente mediante DevTools, se identificó la función trackSearch(query) que concatena directamente el parámetro de la URL dentro de una etiqueta HTML:
document.write('<img src="/resources/images/tracker.gif?searchTerms='+query+'">');
- Causa de la vulnerabilidad: El flujo de datos desde location.search llega sin sanitizar a document.write(), permitiendo romper el contexto del atributo e introducir marcado HTML.
- Payload:
"><svg onload=alert(1)>
- Mitigación: Evitar document.write() con datos no confiables; crear elementos mediante APIs del DOM y validar las URL.
- Referencia: Laboratorio oficial
<a id="laboratorio-4"></a>
4. DOM XSS en el sumidero innerHTML usando la fuente location.search
- Estado: Resuelto según el registro de PortSwigger.
- Source: location.search (parámetro search).
- Sink: element.innerHTML.
- Diagnóstico: El script de búsqueda extrae el valor de la URL y lo asigna directamente a la propiedad innerHTML de un elemento <span>.
document.getElementById('searchMessage').innerHTML = query;
Las etiquetas <script> introducidas mediante innerHTML normalmente no se ejecutan.
- Causa de la vulnerabilidad: Asignación directa de datos controlados por el usuario a innerHTML, permitiendo la inyección de etiquetas HTML con manejadores de eventos.
- Payload:
<img src=x onerror=alert(1)>
- Mitigación: Utilizar textContent para mostrar texto no confiable.
- Referencia: Laboratorio oficial
<a id="laboratorio-5"></a>
5. DOM XSS en el sumidero de atributos href de jQuery usando la fuente location.search
- Estado: Resuelto según el registro de PortSwigger.
- Source: location.search (parámetro returnPath).
- Sink: Función .attr("href", ...) de jQuery.
- Diagnóstico: En la vista de detalle de publicación existe un enlace "Back". El JavaScript de la página captura el parámetro returnPath de la URL y lo asigna dinámicamente al atributo href del elemento <a> mediante jQuery:
$('#backLink').attr("href", (new URLSearchParams(window.location.search)).get('returnPath'));
- Causa de la vulnerabilidad: Ausencia de validación del esquema de la URL asignada al atributo href.
- Payload documentado:
javascript:alert(document.cookie)
- Mitigación: Validar el esquema y destino de las URL antes de asignarlas a href.
- Referencia: Laboratorio oficial
<a id="laboratorio-6"></a>
6. DOM XSS en el sumidero selector de jQuery usando un evento hashchange
- Estado: Resuelto según el registro de PortSwigger.
- Source: location.hash.
- Sink: Selector $() de jQuery.
- Diagnóstico: El código fuente contiene un event listener sobre hashchange que pasa location.hash directamente al selector de jQuery para hacer scroll hacia un encabezado:
$(window).on('hashchange', function(){
    var post = $('section.blog-list h2:contains(' + decodeURIComponent(window.location.hash.slice(1)) + ')');
    if (post) post.get(0).scrollIntoView();
});
- Causa de la vulnerabilidad: En versiones vulnerables de jQuery, una cadena controlada por el usuario puede interpretarse como marcado HTML en lugar de un selector CSS.
- Payload documentado (servidor de explotación del laboratorio):
<iframe src="https://target-lab.web-security-academy.net/#" onload="this.src+='<img src=x onerror=alert(1)>'"></iframe>
- Mitigación: Actualizar jQuery y evitar construir selectores a partir de entradas no confiables.
- Referencia: Laboratorio oficial
<a id="laboratorio-7"></a>
7. XSS reflejado en atributo con corchetes angulares codificados en HTML
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Parámetro GET search.
- Diagnóstico: Al probar caracteres especiales, < y > se transforman en &lt; y &gt;, impidiendo la creación directa de nuevas etiquetas HTML. Sin embargo, el reflejo cae dentro del atributo value de una etiqueta <input>.
<input type="text" name="search" value="INPUT">
Las comillas dobles (") no están codificadas.
- Causa de la vulnerabilidad: Codificación contextual incompleta del valor de un atributo HTML.
- Payload:
" autofocus onfocus=alert(1) x="
- Mitigación: Codificar los valores de atributos HTML y mantener sus delimitadores entre comillas.
- Referencia: Laboratorio oficial
<a id="laboratorio-8"></a>
8. XSS almacenado en atributo href de anchor con comillas dobles codificadas en HTML
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Campo website en el formulario de comentarios.
- Diagnóstico: Al publicar un comentario, el nombre del autor se renderiza como un enlace:
<a id="author" href="WEBSITE_INPUT">Nombre</a>
Al intentar salir del atributo con ", el servidor lo codifica como &quot;.
- Causa de la vulnerabilidad: El servidor no valida adecuadamente el esquema de la URL ingresada.
- Payload:
javascript:alert(1)
- Mitigación: Validar los esquemas de URL permitidos en el servidor y codificar el atributo al renderizarlo.
- Referencia: Laboratorio oficial
<a id="laboratorio-9"></a>
9. XSS reflejado en una cadena JavaScript con corchetes angulares codificados en HTML
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Parámetro GET search.
- Diagnóstico: El input se refleja dentro de un bloque <script> asignado a una variable:
var searchTerms = 'INPUT';
Los caracteres < y > se codifican en HTML, pero la comilla simple (') se refleja sin escapar ni codificar.
- Causa de la vulnerabilidad: Codificación contextual insuficiente de los datos introducidos en una cadena JavaScript.
- Payload:
'-alert(1)-'
- Mitigación: Separar datos y código; utilizar serialización segura para el contexto de salida.
- Referencia: Laboratorio oficial
Nivel Practitioner
<a id="laboratorio-10"></a>
10. DOM XSS en el sumidero document.write usando la fuente location.search dentro de un elemento select
- Estado: Resuelto según el registro de PortSwigger.
- Source: location.search (parámetro storeId).
- Sink: document.write().
- Diagnóstico: El formulario de disponibilidad de stock tiene un script en línea que busca el parámetro storeId en la URL y construye dinámicamente las opciones de un <select>:
var store = (new URLSearchParams(window.location.search)).get('storeId');

document.write('<select name="storeId">');

if(store) {
    document.write('<option selected>'+store+'</option>');
}
- Causa de la vulnerabilidad: Concatenación directa de storeId en document.write() sin codificación contextual.
- Payload (en URL):
?productId=1&storeId=</select><img src=1 onerror=alert(1)>
- Mitigación: Crear las opciones del selector mediante APIs del DOM y asignar texto con textContent.
- Referencia: Laboratorio oficial
<a id="laboratorio-11"></a>
11. DOM XSS en la expresión AngularJS con corchetes angulares y comillas dobles codificadas en HTML
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Parámetro GET search.
- Diagnóstico: En el código fuente se observa el atributo ng-app en la etiqueta <body>, indicando el uso de AngularJS. Aunque determinados caracteres HTML están codificados o escapados, las llaves dobles {{ y }} se reflejan intactas dentro del ámbito de la aplicación Angular.
- Causa de la vulnerabilidad: Interpretación de datos controlados por el usuario como expresiones de AngularJS.
- Payload documentado:
{{$on.constructor('alert(1)')()}}
- Mitigación: Evitar interpretar entradas no confiables como plantillas de AngularJS y migrar dependencias obsoletas.
- Referencia: Laboratorio oficial
<a id="laboratorio-12"></a>
12. DOM XSS reflejado
- Estado: Resuelto según el registro de PortSwigger.
- Source: Respuesta JSON de una petición asíncrona controlada por location.search.
- Sink: eval().
- Diagnóstico: Al buscar un término, el cliente realiza una petición asíncrona a /search-results?search=INPUT que devuelve un objeto JSON:
{
    "results": [],
    "searchTerm": "INPUT"
}
Posteriormente, el archivo searchResults.js procesa la respuesta usando:
eval('var searchResultsObj = ' + this.responseText);
El backend escapa las comillas dobles (\"), pero no escapa adecuadamente la barra invertida (\).
- Causa de la vulnerabilidad: Uso inseguro de eval() para interpretar datos procedentes de una respuesta JSON y escape incompleto de caracteres.
- Payload:
\"-alert(1)}//
- Mitigación: Utilizar JSON.parse() y serialización JSON estándar en lugar de eval().
- Referencia: Laboratorio oficial
<a id="laboratorio-13"></a>
13. DOM XSS almacenado
- Estado: Resuelto según el registro de PortSwigger.
- Source: Respuesta JSON de /post/comments.
- Sink: element.innerHTML.
- Diagnóstico: Al revisar loadCommentsWithVulnerableEscapeHtml.js, se detectó una función de codificación defectuosa antes de asignar el comentario a innerHTML:
function escapeHTML(html) {
    return html.replace('<', '&lt;').replace('>', '&gt;');
}
- Causa de la vulnerabilidad: En JavaScript, cuando .replace() recibe un string como primer argumento, únicamente reemplaza la primera ocurrencia. Por tanto, la función no codifica correctamente todas las apariciones de los caracteres especiales.
- Payload:
<><img src=1 onerror=alert(1)>
- Mitigación: Usar textContent o un sanitizador mantenido cuando sea necesario admitir HTML.
- Referencia: Laboratorio oficial
<a id="laboratorio-14"></a>
14. XSS reflejado con mayoría de etiquetas y atributos bloqueados
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Parámetro GET search protegido por mecanismos de filtrado.
- Diagnóstico: Las peticiones con etiquetas estándar (<script>, <img>, <svg>) devuelven un error 400 Bad Request con el mensaje "Tag is not allowed". Durante las pruebas del laboratorio mediante Burp Intruder se identificaron etiquetas y atributos que no estaban contemplados por el filtro.
- Causa de la vulnerabilidad: Uso de una lista negra (blacklist) incompleta para restringir etiquetas y manejadores de eventos HTML.
- Payload documentado (servidor de explotación del laboratorio):
<iframe src="https://target-lab.web-security-academy.net/?search=%22%3E%3Cbody%20onresize=print()%3E" onload=this.style.width='100px'>
- Mitigación: Evitar depender de listas negras; aplicar codificación contextual de salida.
- Referencia: Laboratorio oficial
<a id="laboratorio-15"></a>
15. XSS reflejado con todas las etiquetas bloqueadas excepto las personalizadas
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Parámetro GET search protegido por mecanismos de filtrado.
- Diagnóstico: Las etiquetas HTML estándar probadas devuelven respuestas de bloqueo, mientras que determinadas etiquetas no estándar pasan sin restricción (200 OK).
- Causa de la vulnerabilidad: Filtrado incompleto de marcado HTML y atributos asociados al comportamiento de los elementos.
- Payload documentado (servidor de explotación del laboratorio):
<script>
location = 'https://target-lab.web-security-academy.net/?search=%3Cxss+id%3Dx+onfocus%3Dalert%28document.cookie%29%20tabindex=1%3E#x';
</script>
- Mitigación: Aplicar codificación contextual o sanitización basada en elementos y atributos permitidos.
- Referencia: Laboratorio oficial
<a id="laboratorio-16"></a>
16. XSS reflejado con algo de marcado SVG permitido
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Parámetro GET search protegido por mecanismos de filtrado.
- Diagnóstico: Tras enumerar etiquetas con Burp Intruder, se comprobó que el filtro bloquea la mayoría de etiquetas HTML, pero permite determinados elementos pertenecientes al espacio de nombres SVG.
- Causa de la vulnerabilidad: Filtrado incompleto de etiquetas y manejadores de eventos pertenecientes a SVG.
- Payload:
<svg><animatetransform onbegin=alert(1)>
- Mitigación: Restringir o sanitizar SVG no confiable mediante una biblioteca mantenida.
- Referencia: Laboratorio oficial
<a id="laboratorio-17"></a>
17. XSS reflejado en la etiqueta de enlace canónica
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: URL de la petición reflejada en el <head>.
- Diagnóstico: En el código fuente de la página principal aparece una etiqueta de enlace canónica:
<link rel="canonical" href="https://target-lab.web-security-academy.net/"/>
Esta etiqueta refleja información de la URL actual. Los corchetes angulares están codificados, pero se identificó una protección insuficiente de los delimitadores del atributo.
- Causa de la vulnerabilidad: Codificación contextual incompleta de los atributos de la etiqueta <link>.
- Payload documentado (añadido a la URL):
?'accesskey='x'onclick='alert(1)
- Mitigación: Construir la URL canónica a partir de valores confiables y codificar el atributo HTML.
- Referencia: Laboratorio oficial
<a id="laboratorio-18"></a>
18. XSS reflejado en una cadena JavaScript con comilla única y barra inversa escapadas
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Parámetro GET search.
- Diagnóstico: El input se refleja dentro de una cadena JavaScript:
var searchTerms = 'INPUT';
El servidor escapa tanto las comillas simples (\') como las barras invertidas (\\). Sin embargo, los caracteres < y > se reflejan sin codificar.
- Causa de la vulnerabilidad: Diferencias entre las reglas de interpretación del parser HTML y del motor JavaScript. El escape de cadenas JavaScript no protege por sí solo el contexto de un elemento <script> dentro de un documento HTML.
- Payload:
</script><img src=1 onerror=alert(1)>
- Mitigación: Separar los datos de los bloques de script y usar una serialización segura para HTML y JavaScript.
- Referencia: Laboratorio oficial
<a id="laboratorio-19"></a>
19. XSS reflejado en una cadena JavaScript con corchetes angulares y comillas dobles codificadas en HTML y comillas simples escapadas
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Parámetro GET search.
- Diagnóstico: El input cae dentro de una cadena JavaScript:
var searchTerms = 'INPUT';
El servidor codifica <, > y " en entidades HTML, y escapa las comillas simples convirtiendo ' en \'. No obstante, omite escapar correctamente la barra invertida (\).
- Causa de la vulnerabilidad: Escape incompleto de caracteres especiales dentro de una cadena JavaScript.
- Payload:
\' -alert(1)//
- Mitigación: Evitar concatenar datos no confiables en código JavaScript; usar serialización contextual segura.
- Referencia: Laboratorio oficial
<a id="laboratorio-20"></a>
20. XSS almacenado en el evento onclick con corchetes angulares y comillas dobles codificadas en HTML y comillas simples y barras invertidas escapadas
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Campo website en el formulario de comentarios.
- Diagnóstico: El valor ingresado se coloca dentro de un manejador de eventos en línea en el enlace del autor:
<a id="author" href="..." onclick="var tracker={track(){}};tracker.track('INPUT');">Nombre</a>
El servidor codifica <, > y ", y escapa ' y \.
- Causa de la vulnerabilidad: Codificación insuficiente en contextos anidados de HTML y JavaScript. El parser HTML interpreta las entidades de los atributos antes de que el motor JavaScript procese el contenido del manejador de eventos.
- Payload documentado:
http://example.com?&apos;-alert(1)-&apos;
- Mitigación: Evitar manejadores inline con datos dinámicos; registrar eventos mediante APIs del DOM.
- Referencia: Laboratorio oficial
<a id="laboratorio-21"></a>
21. XSS reflejado en una plantilla literal con caracteres especiales escapados mediante Unicode
- Estado: Resuelto.
- Vector / Entrada: Parámetro GET search.
- Diagnóstico: La entrada del usuario se incorpora dentro de una plantilla literal de JavaScript delimitada mediante backticks. Los caracteres especiales, como las comillas simples, dobles, barras invertidas y backticks, reciben tratamientos de escape.
- Causa de la vulnerabilidad: La aplicación protege determinados caracteres, pero no neutraliza adecuadamente la interpretación de expresiones dentro de las plantillas literales de JavaScript.
- Conceptos estudiados:
  - Template literals.
  - Interpolación de expresiones.
  - Secuencias de escape Unicode.
  - Diferencias entre cadenas tradicionales y plantillas literales.
Ejemplo de sintaxis JavaScript:
const numero = 10;
const mensaje = `Resultado: ${numero * 2}`;
En este ejemplo, JavaScript evalúa automáticamente la expresión contenida dentro de ${...}.
- Payload de laboratorio:
${alert(1)}
- Mitigación: Evitar incorporar entradas no confiables directamente en plantillas JavaScript ejecutables. Separar los datos del código y utilizar mecanismos seguros de serialización.
- Referencia: Laboratorio oficial
<a id="laboratorio-22"></a>
22. Explotación de Cross-Site Scripting para robar cookies
- Estado: No resuelto.
- Vector / Entrada: Formulario de comentarios de las publicaciones del blog.
- Tipo de vulnerabilidad: Stored XSS.
- Diagnóstico: El laboratorio estudia el impacto que puede tener la ejecución de JavaScript almacenado sobre las cookies accesibles desde el navegador.
- Causa de la vulnerabilidad: Renderización insegura de contenido generado por usuarios, combinada con la posible exposición de cookies a JavaScript.
- Conceptos estudiados:
  - Cookies de sesión.
  - Propiedad document.cookie.
  - Atributo HttpOnly.
  - Peticiones HTTP asíncronas.
  - Comunicaciones entre diferentes orígenes.
  - Burp Collaborator y técnicas Out-of-Band (OAST).
Comportamiento de HttpOnly:
Set-Cookie: session=TOKEN; HttpOnly; Secure; SameSite=Lax
El atributo HttpOnly impide que JavaScript lea directamente la cookie protegida. Sin embargo, el navegador puede continuar enviándola en las solicitudes correspondientes.
- Limitación encontrada: No se completó la fase de recepción y verificación de datos mediante el servicio externo requerido por el laboratorio.
- Resultado: Vulnerabilidad estudiada conceptualmente, sin confirmar una captura exitosa de cookies.
- Mitigación: Codificación contextual, eliminación de sinks inseguros, HttpOnly, Secure y una política CSP adecuada.
- Referencia: Laboratorio oficial
<a id="laboratorio-23"></a>
23. Explotación de Cross-Site Scripting para capturar contraseñas
- Estado: No resuelto.
- Tipo de vulnerabilidad: Stored XSS.
- Diagnóstico: El laboratorio demuestra los riesgos derivados de ejecutar JavaScript no autorizado dentro de un documento perteneciente a una aplicación legítima.
- Causa de la vulnerabilidad: La aplicación permite que contenido controlado por un usuario sea interpretado como código ejecutable en el navegador.
- Conceptos estudiados:
  - Manipulación dinámica del DOM.
  - Formularios HTML.
  - Campos de autenticación.
  - Manejadores de eventos.
  - Gestores de contraseñas y autocompletado.
  - Comunicaciones Out-of-Band.
Ejemplo de estructura de un campo de contraseña:
<input type="password" name="password">
El atributo type="password" oculta visualmente los caracteres introducidos, pero no constituye por sí mismo un mecanismo criptográfico ni garantiza que el valor sea inaccesible para JavaScript ejecutado en el documento.
- Limitación encontrada: No se completó la explotación práctica. No se dispone de evidencia suficiente para determinar la causa técnica exacta del fallo.
- Resultado: Laboratorio pendiente de validación práctica.
- Mitigación: Prevenir XSS, aplicar CSP como defensa adicional y utilizar mecanismos de autenticación resistentes al phishing.
- Referencia: Laboratorio oficial
<a id="laboratorio-24"></a>
24. Explotación de XSS para eludir las defensas CSRF
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Formulario de comentarios del blog.
- Tipo de vulnerabilidad: Stored XSS.
- Diagnóstico: Se estudió la relación entre la ejecución de JavaScript dentro del origen de una aplicación y las operaciones protegidas mediante tokens CSRF.
- Causa de la vulnerabilidad: Una vulnerabilidad XSS puede comprometer el modelo de confianza utilizado por las defensas CSRF, puesto que el código se ejecuta dentro del contexto de la aplicación legítima.
- Conceptos estudiados:
  - XMLHttpRequest.
  - Fetch API.
  - Peticiones GET y POST.
  - Cookies de sesión.
  - Same-Origin Policy.
  - Tokens CSRF.
  - Operaciones autenticadas.
Ejemplo de estructura de una petición HTTP protegida mediante CSRF:
POST /account/update HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded
Cookie: session=SESSION_TOKEN

email=usuario%40example.com&csrf=CSRF_TOKEN
El token CSRF y la cookie de sesión cumplen funciones diferentes:
- La cookie permite asociar la petición con una sesión.
- El token ayuda a impedir la aceptación de solicitudes falsificadas.
- Resultado: Laboratorio marcado como resuelto. No se conserva el registro completo del procedimiento de explotación realizado.
- Mitigación: Corregir la vulnerabilidad XSS, validar correctamente los tokens CSRF y aplicar controles adicionales de autorización y reautenticación para operaciones sensibles.
- Referencia: Laboratorio oficial
<a id="laboratorio-29"></a>
29. XSS reflejado protegido por CSP estricta con Dangling Markup Injection
- Estado: No resuelto.
- Vector / Entrada: Parámetro email de la página de cuenta.
- Diagnóstico: Inicialmente se analizaron los campos del formulario de comentarios, observando que los caracteres especiales se encontraban codificados correctamente en determinados contextos.
Posteriormente, el análisis se trasladó al formulario de modificación del correo electrónico de la cuenta.

Formulario analizado:
<form class="login-form"
      name="change-email-form"
      action="/my-account/change-email"
      method="POST">

    <label>Email</label>

    <input required
           type="email"
           name="email"
           value="">

    <input required
           type="hidden"
           name="csrf"
           value="CSRF_TOKEN">

    <button type="submit">
        Update email
    </button>

</form>
Se identificó que el atributo type="email" implementa una validación del lado del cliente. Las modificaciones realizadas desde DevTools afectan al DOM local, pero no modifican directamente el código almacenado en el servidor.

Petición HTTP legítima analizada:
POST /my-account/change-email HTTP/2
Host: LABORATORIO
Cookie: session=SESSION_TOKEN
Content-Type: application/x-www-form-urlencoded

email=hola123%40gmail.com&csrf=CSRF_TOKEN
Respuesta HTTP:
HTTP/2 302 Found
Location: /my-account?id=wiener
Content-Length: 0
Política CSP observada:
Content-Security-Policy:
    default-src 'self';
    object-src 'none';
    style-src 'self';
    script-src 'self';
    img-src 'self';
    base-uri 'none';
- Causa de la vulnerabilidad: Codificación contextual insuficiente de datos incorporados al marcado HTML, combinada con una política CSP que no restringe específicamente todos los comportamientos de los formularios.
- Conceptos estudiados:
  - Dangling Markup Injection.
  - Validación del lado del cliente.
  - Manipulación del DOM.
  - Token CSRF.
  - Content Security Policy.
  - Directiva form-action.
  - Directiva connect-src.
  - Reglas de respaldo de default-src.
  - Atributos HTML de formularios y botones.
Comportamiento de las directivas CSP:
Directiva	Utiliza default-src como respaldo
script-src	Sí
style-src	Sí
img-src	Sí
connect-src	Sí
object-src	Sí
form-action	No
base-uri	No
frame-ancestors	No


La directiva connect-src controla determinadas conexiones realizadas mediante interfaces como Fetch y XMLHttpRequest.

La directiva form-action controla los destinos permitidos para los formularios HTML y no utiliza default-src como respaldo.
- Resultado: Se estudió el código de la solución oficial y se comprendieron los mecanismos implicados, pero no se completó la explotación práctica.
- Mitigación: Aplicar codificación contextual a los atributos HTML, validar los datos en el servidor, restringir los destinos de los formularios y proteger las operaciones sensibles.
Ejemplo de política CSP reforzada:
Content-Security-Policy:
    default-src 'self';
    script-src 'self';
    style-src 'self';
    img-src 'self';
    object-src 'none';
    connect-src 'self';
    form-action 'self';
    base-uri 'none';
    frame-ancestors 'self';
- Referencia: Laboratorio oficial
Nivel Expert
<a id="laboratorio-25"></a>
25. XSS reflejado con escape del sandbox de AngularJS sin cadenas
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Parámetro GET search.
- Contexto: Expresiones interpretadas por AngularJS.
- Diagnóstico: El laboratorio presenta una aplicación que incorpora datos controlados por el usuario dentro del contexto de evaluación de expresiones AngularJS, aplicando restricciones adicionales sobre las cadenas y determinadas funciones.
- Causa de la vulnerabilidad: Interpretación insegura de datos como expresiones de una plantilla del lado del cliente.
- Conceptos estudiados:
  - Client-Side Template Injection (CSTI).
  - Sandbox de AngularJS.
  - Objetos y propiedades JavaScript.
  - Prototipos.
  - Evaluación dinámica de expresiones.
Ejemplo básico de una expresión AngularJS:
<div ng-app>
    {{ 5 + 5 }}
</div>
AngularJS interpreta la expresión y representa su resultado en el documento.

La existencia de restricciones sobre caracteres especiales no garantiza que una expresión controlada por el usuario sea segura.
- Resultado: Laboratorio marcado como resuelto. El registro detallado del vector utilizado no se encuentra disponible.
- Mitigación: No incorporar entradas no confiables en expresiones de plantillas, evitar versiones obsoletas de frameworks y separar los datos del código ejecutable.
- Referencia: Laboratorio oficial
<a id="laboratorio-26"></a>
26. XSS reflejado con escape del sandbox de AngularJS y CSP
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Parámetro GET search.
- Contexto: AngularJS bajo una política Content Security Policy.
- Diagnóstico: La aplicación utiliza AngularJS para interpretar expresiones en el documento HTML. Adicionalmente, implementa una política CSP destinada a restringir la ejecución de determinados scripts.
- Causa de la vulnerabilidad: La aplicación permite que datos no confiables sean evaluados como expresiones por un framework autorizado dentro de la política de seguridad.
- Conceptos estudiados:
  - Client-Side Template Injection.
  - Eventos del navegador.
  - Evaluación de expresiones AngularJS.
  - Objetos globales de JavaScript.
  - Content Security Policy.
  - Limitaciones de los sandboxes.
Ejemplo de política CSP:
Content-Security-Policy: default-src 'self'; script-src 'self';
La directiva script-src 'self' permite cargar scripts procedentes del mismo origen, pero no garantiza que todos los scripts autorizados procesen los datos de forma segura.
- Resultado: Laboratorio marcado como resuelto. El procedimiento exacto de explotación queda pendiente de incorporar al registro.
- Mitigación: Corregir la interpretación insegura de plantillas, eliminar dependencias obsoletas y utilizar CSP como medida de defensa en profundidad.
- Referencia: Laboratorio oficial
<a id="laboratorio-27"></a>
27. XSS reflejado con manejadores de eventos y atributos href bloqueados
- Estado: Resuelto según el registro de PortSwigger.
- Vector / Entrada: Parámetro GET search.
- Diagnóstico: El laboratorio implementa restricciones sobre los manejadores de eventos HTML y los atributos href, aunque permite determinados elementos de marcado.
- Causa de la vulnerabilidad: El filtrado de etiquetas y atributos no contempla completamente las posibilidades de interpretación y modificación del marcado SVG.
- Conceptos estudiados:
  - SVG (Scalable Vector Graphics).
  - Espacios de nombres HTML y SVG.
  - Atributos dinámicos.
  - Animaciones SVG.
  - Limitaciones de los filtros basados en listas negras.
Ejemplo de marcado SVG legítimo:
<svg width="200" height="100">
    <circle cx="50" cy="50" r="30" fill="blue"/>
</svg>
SVG dispone de elementos y atributos propios que deben considerarse al sanitizar contenido introducido por usuarios.
- Resultado: Laboratorio marcado como resuelto. No se conserva el análisis original completo de las pruebas realizadas.
- Mitigación: Utilizar bibliotecas de sanitización mantenidas, restringir el marcado permitido y aplicar codificación contextual de salida.
- Referencia: Laboratorio oficial
<a id="laboratorio-28"></a>
28. XSS reflejado en una URL de JavaScript con algunos caracteres bloqueados
- Estado: Resuelto.
- Vector / Entrada: Datos de la URL incorporados al enlace de navegación Back to Blog.
- Diagnóstico: Durante la inspección del código fuente se identificó un enlace que ejecuta JavaScript directamente mediante el esquema javascript:.
Fragmento de código vulnerable:
<a href="javascript:fetch('/analytics',
    {method:'post',body:'/post%3fpostId%3d5'})
    .finally(_ => window.location = '/')">
    Back to Blog
</a>
El código realiza una petición HTTP POST hacia /analytics y posteriormente modifica la ubicación del navegador.

Se analizaron las restricciones aplicadas a las comillas, los paréntesis y otros caracteres especiales.
- Causa de la vulnerabilidad: Incorporación insegura de datos controlados por el usuario dentro de código JavaScript situado en un atributo HTML.
- Conceptos estudiados:
  - URLs con esquema javascript:.
  - Fetch API.
  - Promesas y método .finally().
  - Funciones flecha.
  - Sentencia throw.
  - Manejador global window.onerror.
  - Operador coma.
  - Comentarios de bloque como separadores léxicos.
  - Coerción implícita de tipos.
  - Método toString().
Ejemplo de función flecha:
const duplicar = numero => {
    return numero * 2;
};
Ejemplo de manejo de excepciones:
try {
    throw 1337;
} catch (error) {
    console.log(error);
}
La sentencia throw lanza una excepción. No constituye necesariamente un error de sintaxis.

Ejemplo de comentarios como separadores:
let/**/numero = 10;
Ejemplo de coerción implícita:
const objeto = {
    toString() {
        return "50";
    }
};

let resultado = objeto + 10;

console.log(resultado);
console.log(typeof resultado);
Resultado:
5010
string
JavaScript convierte el objeto en un valor primitivo y realiza la concatenación.
- Resultado: Se analizó la solución del laboratorio y se reforzaron los mecanismos de JavaScript involucrados mediante ejercicios independientes.
- Mitigación: Evitar URLs JavaScript construidas dinámicamente y sustituirlas por mecanismos de navegación y manejadores de eventos seguros.
- Referencia: Laboratorio oficial
<a id="laboratorio-30"></a>
30. XSS reflejado protegido por Content Security Policy con bypass CSP
- Estado: Resuelto.
- Vector / Entrada: Parámetros GET search y token.
- Diagnóstico: Durante las pruebas de inyección de JavaScript se identificó que el navegador bloqueaba la ejecución de scripts inline y generaba automáticamente reportes de infracciones CSP.
Inicialmente, se confundió la petición POST del reporte con la petición utilizada para realizar la búsqueda. Posteriormente, se identificó que ambas corresponden a operaciones HTTP diferentes.

Petición de reporte capturada:
POST /csp-report?token= HTTP/2
Host: LABORATORIO
Content-Type: application/csp-report
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: no-cors
Sec-Fetch-Dest: report
Cuerpo JSON del reporte:
{
    "csp-report": {
        "document-uri": "https://LABORATORIO/",
        "violated-directive": "script-src-elem",
        "effective-directive": "script-src-elem",
        "original-policy": "default-src 'self'; object-src 'none'; script-src 'self'; style-src 'self'; report-uri /csp-report?token=",
        "disposition": "enforce",
        "blocked-uri": "inline",
        "line-number": 81,
        "column-number": 59,
        "status-code": 200,
        "script-sample": ""
    }
}
Respuesta HTTP observada:
HTTP/2 200 OK
Content-Security-Policy: default-src 'self'; object-src 'none'; script-src 'self'; style-src 'self'; report-uri /csp-report?token=
X-Frame-Options: SAMEORIGIN
Content-Length: 0
- Causa de la vulnerabilidad: Construcción insegura de la cabecera Content Security Policy utilizando datos controlados por el usuario. Esto compromete la integridad de la propia política de seguridad.
- Conceptos estudiados:
  - Content Security Policy.
  - Directiva report-uri.
  - Directiva script-src-elem.
  - Expresión 'unsafe-inline'.
  - Reportes JSON.
  - Peticiones HTTP POST generadas por el navegador.
  - Diferencias entre cabeceras y cuerpo HTTP.
  - Políticas Enforce y Report-Only.
Interpretación de los campos del reporte:
Campo	Función
document-uri	Documento donde ocurrió la infracción
effective-directive	Directiva efectiva aplicada
original-policy	Política CSP original
blocked-uri	Recurso o comportamiento infractor
disposition	Modo de aplicación de la política
line-number	Línea asociada a la infracción
column-number	Columna asociada a la infracción
status-code	Estado HTTP del documento


Diferencias entre Enforce y Report-Only:
Comportamiento	Enforce	Report-Only
Detecta infracciones	Sí	Sí
Genera reportes si está configurado	Sí	Sí
Bloquea según la política	Sí	No


Un reporte CSP con blocked-uri: inline no garantiza por sí solo que el código haya sido bloqueado. Es necesario comprobar el valor de disposition.

Asimismo, un código de estado HTTP 200 OK no demuestra que un script haya sido ejecutado correctamente.
- Resultado: Laboratorio marcado como resuelto y análisis de la vulnerabilidad mediante peticiones HTTP y reportes CSP.
- Mitigación: Construir las cabeceras de seguridad a partir de configuraciones confiables, evitar concatenar entradas de usuario dentro de directivas CSP y corregir la vulnerabilidad XSS subyacente.
- Referencia: Laboratorio oficial
Resumen final de laboratorios
Nivel	Total	Resueltos	No resueltos
Apprentice	9	9	0
Practitioner	16	13	3
Expert	5	5	0
Total	30	27	3


Porcentaje de resolución: 90 %.
Conocimientos adquiridos
Vulnerabilidades web
- Reflected XSS.
- Stored XSS.
- DOM-based XSS.
- Reflected DOM XSS.
- Stored DOM XSS.
- HTML Injection.
- Client-Side Template Injection.
- Dangling Markup Injection.
JavaScript y DOM
- Sources y sinks.
- document.write().
- innerHTML.
- eval().
- location.search.
- location.hash.
- Eventos del navegador.
- Funciones flecha.
- Template literals.
- Manejo de excepciones.
- Coerción implícita de tipos.
- Manipulación dinámica del DOM.
- Fetch API y XMLHttpRequest.
HTTP y codificación
- Métodos HTTP GET y POST.
- Estructura de peticiones y respuestas.
- Cabeceras y cuerpo HTTP.
- Parámetros URL.
- Content-Type y Accept.
- Códigos de estado HTTP.
- Codificación HTML.
- Codificación URL.
- Escape de cadenas JavaScript.
- Codificación contextual.
- Sanitización y validación de entradas.
Mecanismos de seguridad
- Content Security Policy.
- Tokens CSRF.
- Same-Origin Policy.
- HttpOnly.
- Secure.
- SameSite.
- X-Frame-Options.
- Reportes de infracciones CSP.
- Enforce y Report-Only.
- Limitaciones de los filtros basados en listas negras.
Herramientas utilizadas
- Burp Suite Community Edition.
- Burp Proxy.
- Burp Repeater.
- Burp Intruder.
- Browser Developer Tools.
- PortSwigger Exploit Server.
- PortSwigger Web Security Academy.
Limitaciones y trabajo pendiente
Los siguientes laboratorios no fueron completados:
1. Exploiting cross-site scripting to steal cookies.
2. Exploiting cross-site scripting to capture passwords.
3. Reflected XSS protected by very strict CSP, with dangling markup attack.
Se identificaron limitaciones relacionadas con la recepción de comunicaciones externas en algunos ejercicios. No se verificó individualmente que todos los laboratorios pendientes requirieran Burp Suite Professional.

Algunos laboratorios fueron resueltos mediante análisis independiente y otros con apoyo de las soluciones oficiales. El estado de resolución no implica necesariamente una explotación autónoma.
Conclusiones
El desarrollo de estos laboratorios permitió comprender que Cross-Site Scripting no se limita a la inyección directa de etiquetas script.

La identificación de una vulnerabilidad requiere analizar el contexto de salida, los mecanismos de codificación, el flujo de datos entre sources y sinks y las diferentes etapas de interpretación realizadas por el navegador.

También se comprobó que mecanismos como CSP, los tokens CSRF y los atributos de seguridad de las cookies constituyen capas complementarias de protección, pero no sustituyen el desarrollo seguro ni la corrección de las vulnerabilidades subyacentes.

La siguiente etapa de formación estará orientada a la prevención, mitigación y corrección de vulnerabilidades web, complementando los conocimientos ofensivos con capacidades defensivas.
Aviso legal
Este repositorio tiene fines exclusivamente educativos.

