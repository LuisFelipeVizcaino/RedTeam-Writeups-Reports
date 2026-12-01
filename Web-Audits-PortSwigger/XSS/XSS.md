# PortSwigger Web Security Academy — Cross-Site Scripting (XSS) Write-ups

## Descripción

Documentación técnica y análisis de 30 laboratorios de Cross-Site Scripting (XSS) de PortSwigger Web Security Academy, distribuidos en tres niveles de dificultad.

| Nivel | Total | Resueltos | No resueltos |
| --- | ---: | ---: | ---: |
| Apprentice | 9 | 9 | 0 |
| Practitioner | 16 | 13 | 3 |
| Expert | 5 | 5 | 0 |
| **Total** | **30** | **27** | **3** |

**Porcentaje de resolución: 90 %.**

El objetivo de este repositorio es documentar la metodología de diagnóstico, la identificación de contextos de ejecución, el rastreo de sources y sinks en el DOM, el comportamiento de los parsers HTML y JavaScript, la codificación contextual y el análisis de mecanismos de seguridad como Content Security Policy (CSP) y tokens CSRF.

Se incluyen tanto los laboratorios resueltos como aquellos que fueron estudiados conceptualmente, pero cuya explotación no se completó.

Todas las pruebas se realizaron en entornos educativos autorizados de PortSwigger Web Security Academy.

---

## Índice

- [Nivel Apprentice](#nivel-apprentice)
- [Nivel Practitioner](#nivel-practitioner)
- [Nivel Expert](#nivel-expert)
- [Conocimientos adquiridos](#conocimientos-adquiridos)
- [Herramientas utilizadas](#herramientas-utilizadas)
- [Limitaciones y trabajo pendiente](#limitaciones-y-trabajo-pendiente)
- [Conclusiones](#conclusiones)
- [Aviso legal](#aviso-legal)

---

## Nivel Apprentice

### 1. XSS reflejado en contexto HTML sin nada codificado

- **Estado:** Resuelto.
- **Vector / Entrada:** Parámetro GET `search` en el buscador principal.
- **Diagnóstico:** Al enviar caracteres especiales como `<`, `>`, `"` y `'`, se observó que el valor se refleja literalmente dentro de una etiqueta de encabezado sin aplicar codificación de entidades HTML.

```html
<h1>0 search results for 'INPUT'</h1>
```

- **Causa de la vulnerabilidad:** El servidor inserta la entrada del usuario directamente en el cuerpo del documento HTML sin aplicar codificación contextual de salida.
- **Payload:**

```html
<script>alert(1)</script>
```

- **Mitigación:** Aplicar codificación contextual de salida y utilizar mecanismos de renderización que interpreten la entrada como texto.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded)

---

### 2. XSS almacenado en contexto HTML sin nada codificado

- **Estado:** Resuelto.
- **Vector / Entrada:** Campo `comment` del formulario de comentarios.
- **Diagnóstico:** El comentario enviado se almacena en el backend y posteriormente se renderiza en el HTML de la publicación, manteniendo intactos los caracteres especiales.
- **Causa de la vulnerabilidad:** Ausencia de codificación contextual al renderizar contenido generado por usuarios dentro de etiquetas `<p>`.
- **Payload:**

```html
<img src=x onerror=alert(1)>
```

- **Mitigación:** Codificar los comentarios al renderizarlos. Si la aplicación permite contenido HTML, utilizar una biblioteca de sanitización mantenida.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded)

---

### 3. DOM XSS en document.write usando location.search

- **Estado:** Resuelto.
- **Source:** `location.search`.
- **Sink:** `document.write()`.
- **Vector / Entrada:** Parámetro `search`.
- **Diagnóstico:** Mediante la inspección del código JavaScript se identificó la función `trackSearch(query)`, que concatena directamente el parámetro de búsqueda dentro de una etiqueta HTML.

```javascript
document.write('<img src="/resources/images/tracker.gif?searchTerms='+query+'">');
```

- **Causa de la vulnerabilidad:** Los datos controlados por el usuario llegan a `document.write()` sin codificación contextual, permitiendo que sean interpretados como marcado HTML.
- **Payload:**

```html
"><svg onload=alert(1)>
```

- **Mitigación:** Evitar `document.write()` con datos no confiables. Utilizar APIs seguras del DOM y validar las URL.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink)

---

### 4. DOM XSS en innerHTML usando location.search

- **Estado:** Resuelto.
- **Source:** `location.search`.
- **Sink:** `element.innerHTML`.
- **Vector / Entrada:** Parámetro `search`.
- **Diagnóstico:** El script de búsqueda obtiene un valor de la URL y lo asigna directamente a la propiedad `innerHTML`.

```javascript
document.getElementById('searchMessage').innerHTML = query;
```

Las etiquetas `<script>` introducidas mediante `innerHTML` normalmente no se ejecutan. Sin embargo, existen otros elementos HTML capaces de generar comportamientos ejecutables.

- **Causa de la vulnerabilidad:** Asignación directa de datos no confiables a un sink que interpreta marcado HTML.
- **Payload:**

```html
<img src=x onerror=alert(1)>
```

- **Mitigación:** Utilizar `textContent` cuando únicamente sea necesario mostrar texto.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink)

---

### 5. DOM XSS en el atributo href de jQuery usando location.search

- **Estado:** Resuelto.
- **Source:** `location.search`.
- **Sink:** Método `.attr()` de jQuery.
- **Vector / Entrada:** Parámetro `returnPath`.
- **Diagnóstico:** El enlace de navegación recibe dinámicamente un valor procedente de la URL.

```javascript
$('#backLink').attr(
    "href",
    (new URLSearchParams(window.location.search)).get('returnPath')
);
```

- **Causa de la vulnerabilidad:** Ausencia de validación del esquema de la URL asignada al atributo `href`.
- **Payload:**

```text
javascript:alert(document.cookie)
```

- **Mitigación:** Validar los esquemas y destinos permitidos antes de asignar URL controladas por usuarios.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink)

---

### 6. DOM XSS en el selector de jQuery mediante hashchange

- **Estado:** Resuelto.
- **Source:** `location.hash`.
- **Sink:** Selector `$()` de jQuery.
- **Diagnóstico:** Se identificó un manejador del evento `hashchange` que introduce datos de la URL dentro de un selector de jQuery.

```javascript
$(window).on('hashchange', function(){
    var post = $('section.blog-list h2:contains(' +
        decodeURIComponent(window.location.hash.slice(1)) + ')');

    if (post) post.get(0).scrollIntoView();
});
```

- **Causa de la vulnerabilidad:** En versiones vulnerables de jQuery, determinadas cadenas pueden ser interpretadas como marcado HTML en lugar de selectores.
- **Conceptos estudiados:**
    - Evento `hashchange`.
    - Fragmentos de URL.
    - `decodeURIComponent()`.
    - Selectores jQuery.
    - Interpretación dinámica de HTML.
- **Mitigación:** Actualizar jQuery y evitar la construcción de selectores mediante concatenación de entradas no confiables.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-selector-hash-change-event)

---

### 7. XSS reflejado en atributo con corchetes angulares codificados

- **Estado:** Resuelto.
- **Vector / Entrada:** Parámetro GET `search`.
- **Diagnóstico:** Los caracteres `<` y `>` se convierten en entidades HTML. Sin embargo, las comillas dobles no reciben una codificación adecuada dentro del atributo `value`.

```html
<input type="text" name="search" value="INPUT">
```

- **Causa de la vulnerabilidad:** Codificación contextual incompleta de atributos HTML.
- **Payload:**

```text
" autofocus onfocus=alert(1) x="
```

- **Mitigación:** Aplicar codificación específica para atributos HTML y evitar construir marcado mediante concatenación.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded)

---

### 8. XSS almacenado en href con comillas dobles codificadas

- **Estado:** Resuelto.
- **Vector / Entrada:** Campo `website` del formulario de comentarios.
- **Diagnóstico:** El valor introducido por el usuario aparece en el atributo `href` del enlace correspondiente al autor.

```html
<a id="author" href="WEBSITE_INPUT">Nombre</a>
```

Las comillas dobles reciben codificación HTML, pero no existe una validación suficiente del esquema de la URL.

- **Causa de la vulnerabilidad:** Aceptación de esquemas de URL potencialmente ejecutables.
- **Payload:**

```text
javascript:alert(1)
```

- **Mitigación:** Validar las URL en el servidor mediante una lista de esquemas permitidos.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-href-attribute-double-quotes-html-encoded)

---

### 9. XSS reflejado en cadena JavaScript con corchetes angulares codificados

- **Estado:** Resuelto.
- **Vector / Entrada:** Parámetro GET `search`.
- **Diagnóstico:** El valor introducido aparece dentro de una cadena JavaScript.

```javascript
var searchTerms = 'INPUT';
```

Los caracteres `<` y `>` se codifican, pero la comilla simple permanece sin escapar.

- **Causa de la vulnerabilidad:** Codificación insuficiente dentro del contexto de una cadena JavaScript.
- **Payload:**

```javascript
'-alert(1)-'
```

- **Mitigación:** Separar los datos del código ejecutable y utilizar mecanismos seguros de serialización.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded)

---

## Nivel Practitioner

### 10. DOM XSS en document.write dentro de un elemento select

- **Estado:** Resuelto.
- **Source:** `location.search`.
- **Sink:** `document.write()`.
- **Vector / Entrada:** Parámetro `storeId`.
- **Diagnóstico:** El formulario de disponibilidad de productos construye dinámicamente las opciones de un elemento `select` utilizando información de la URL.

```javascript
var store = (new URLSearchParams(window.location.search)).get('storeId');

document.write('<select name="storeId">');

if (store) {
    document.write('<option selected>'+store+'</option>');
}
```

- **Causa de la vulnerabilidad:** Concatenación directa de datos controlados por el usuario dentro de marcado HTML.
- **Payload documentado:**

```text
?productId=1&storeId=</select><img src=1 onerror=alert(1)>
```

- **Mitigación:** Crear las opciones mediante APIs del DOM y validar los identificadores de las tiendas disponibles.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink-inside-select-element)

---

### 11. DOM XSS en expresiones AngularJS

- **Estado:** Resuelto.
- **Vector / Entrada:** Parámetro GET `search`.
- **Diagnóstico:** La presencia del atributo `ng-app` indica que la aplicación utiliza AngularJS. Determinados caracteres HTML están codificados, pero las expresiones delimitadas mediante llaves dobles permanecen dentro del contexto de evaluación.
- **Causa de la vulnerabilidad:** Interpretación de datos controlados por el usuario como expresiones de AngularJS.

```html
<div ng-app>
    {{ 5 + 5 }}
</div>
```

- **Conceptos estudiados:**
    - AngularJS.
    - Client-Side Template Injection.
    - Evaluación dinámica de expresiones.
    - Diferencias entre codificación HTML y seguridad de plantillas.
- **Mitigación:** Evitar introducir entradas no confiables en expresiones ejecutables y eliminar dependencias obsoletas.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-angularjs-expression)

---

### 12. DOM XSS reflejado

- **Estado:** Resuelto.
- **Source:** Respuesta JSON de una petición asíncrona.
- **Sink:** `eval()`.
- **Vector / Entrada:** Parámetro `search`.
- **Diagnóstico:** La aplicación realiza una petición a `/search-results?search=INPUT`, cuya respuesta contiene datos JSON.

```json
{
    "results": [],
    "searchTerm": "INPUT"
}
```

Posteriormente, el código JavaScript interpreta la respuesta mediante:

```javascript
eval('var searchResultsObj = ' + this.responseText);
```

El backend escapa las comillas dobles, pero no procesa correctamente las barras invertidas.

- **Causa de la vulnerabilidad:** Uso de `eval()` para interpretar información no confiable y escape incompleto de caracteres.
- **Mitigación:** Utilizar `JSON.parse()` para interpretar respuestas JSON y evitar la evaluación dinámica de código.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-reflected)

---

### 13. DOM XSS almacenado

- **Estado:** Resuelto.
- **Source:** Respuesta JSON de `/post/comments`.
- **Sink:** `element.innerHTML`.
- **Diagnóstico:** Se identificó una función de codificación defectuosa en `loadCommentsWithVulnerableEscapeHtml.js`.

```javascript
function escapeHTML(html) {
    return html.replace('<', '&lt;').replace('>', '&gt;');
}
```

Cuando `replace()` recibe una cadena como primer argumento, únicamente reemplaza la primera coincidencia.

- **Causa de la vulnerabilidad:** La función no procesa todas las apariciones de los caracteres especiales antes de introducir el contenido en `innerHTML`.
- **Payload:**

```html
<><img src=1 onerror=alert(1)>
```

- **Mitigación:** Utilizar `textContent` o una biblioteca de sanitización mantenida cuando sea necesario permitir HTML.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-stored)

---

### 14. XSS reflejado con mayoría de etiquetas y atributos bloqueados

- **Estado:** Resuelto.
- **Vector / Entrada:** Parámetro GET `search`.
- **Diagnóstico:** Las peticiones que contienen etiquetas HTML habituales devuelven respuestas `400 Bad Request` con mensajes de bloqueo.

Mediante las pruebas realizadas con Burp Intruder se identificaron elementos y atributos que no estaban contemplados por el mecanismo de filtrado.

- **Causa de la vulnerabilidad:** Uso de listas negras incompletas para restringir etiquetas HTML y manejadores de eventos.
- **Conceptos estudiados:**
    - Fuzzing.
    - Burp Intruder.
    - Filtrado de etiquetas.
    - Manejadores de eventos HTML.
    - Diferencias entre códigos HTTP `200` y `400`.
- **Mitigación:** Aplicar codificación contextual y utilizar mecanismos de sanitización basados en listas de elementos permitidos.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-most-tags-and-attributes-blocked)

---

### 15. XSS reflejado con etiquetas personalizadas permitidas

- **Estado:** Resuelto.
- **Vector / Entrada:** Parámetro GET `search`.
- **Diagnóstico:** Las etiquetas HTML estándar probadas son bloqueadas, mientras que determinados elementos no estándar permanecen permitidos.
- **Causa de la vulnerabilidad:** Filtrado incompleto del marcado HTML y de los atributos relacionados con el comportamiento de los elementos.
- **Conceptos estudiados:**
    - Elementos HTML no estándar.
    - Atributo `tabindex`.
    - Eventos de foco.
    - Fragmentos de URL.
    - Limitaciones de las listas negras.
- **Mitigación:** Restringir explícitamente los elementos y atributos permitidos mediante mecanismos de sanitización mantenidos.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-all-standard-tags-blocked)

---

### 16. XSS reflejado con marcado SVG permitido

- **Estado:** Resuelto.
- **Vector / Entrada:** Parámetro GET `search`.
- **Diagnóstico:** El mecanismo de filtrado bloquea numerosas etiquetas HTML, pero permite determinados elementos pertenecientes al espacio de nombres SVG.
- **Causa de la vulnerabilidad:** Filtrado incompleto de elementos y manejadores de eventos SVG.
- **Payload documentado:**

```html
<svg><animatetransform onbegin=alert(1)>
```

- **Conceptos estudiados:**
    - SVG.
    - Animaciones.
    - Manejadores de eventos.
    - Espacios de nombres.
- **Mitigación:** Sanitizar adecuadamente el marcado SVG o impedir su introducción cuando no sea necesario.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-some-svg-markup-allowed)

---

### 17. XSS reflejado en etiqueta de enlace canónica

- **Estado:** Resuelto.
- **Vector / Entrada:** URL de la petición.
- **Diagnóstico:** La página incorpora una etiqueta de enlace canónica dentro del encabezado HTML.

```html
<link rel="canonical" href="https://example.com/">
```

La etiqueta refleja información de la URL actual y presenta una protección insuficiente de los delimitadores de atributos.

- **Causa de la vulnerabilidad:** Codificación contextual incompleta dentro de atributos HTML.
- **Conceptos estudiados:**
    - Etiquetas de enlace canónico.
    - Atributo `href`.
    - Atributo `accesskey`.
    - Interacción mediante teclado.
    - Contexto de atributos HTML.
- **Mitigación:** Generar las URL canónicas mediante datos confiables y aplicar codificación contextual de atributos.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-canonical-link-tag)

---

### 18. XSS reflejado en JavaScript con comillas simples y barras invertidas escapadas

- **Estado:** Resuelto.
- **Vector / Entrada:** Parámetro GET `search`.
- **Diagnóstico:** El dato introducido se refleja dentro de una cadena JavaScript.

```javascript
var searchTerms = 'INPUT';
```

Las comillas simples y barras invertidas reciben tratamientos de escape, mientras que los caracteres `<` y `>` permanecen sin codificar.

- **Causa de la vulnerabilidad:** El escape de cadenas JavaScript no protege por sí solo el contexto HTML de un elemento `script`.

El navegador identifica los límites del elemento HTML antes de entregar su contenido al motor JavaScript.

- **Payload documentado:**

```html
</script><img src=1 onerror=alert(1)>
```

- **Mitigación:** Evitar introducir datos no confiables directamente dentro de elementos `script`.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-single-quote-backslash-escaped)

---

### 19. XSS reflejado en JavaScript con comillas escapadas y caracteres HTML codificados

- **Estado:** Resuelto.
- **Vector / Entrada:** Parámetro GET `search`.
- **Diagnóstico:** El valor introducido se incorpora dentro de una cadena JavaScript.

```javascript
var searchTerms = 'INPUT';
```

El servidor codifica los caracteres `<`, `>` y `"`, y escapa las comillas simples. Sin embargo, no procesa adecuadamente las barras invertidas.

- **Causa de la vulnerabilidad:** Escape incompleto de los caracteres especiales que intervienen en la sintaxis de JavaScript.
- **Conceptos estudiados:**
    - Secuencias de escape.
    - Barras invertidas.
    - Cadenas JavaScript.
    - Codificación contextual.
- **Mitigación:** Utilizar mecanismos seguros de serialización y evitar la construcción dinámica de código.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-double-quotes-encoded-single-quotes-escaped)

---

### 20. XSS almacenado en el evento onclick

- **Estado:** Resuelto.
- **Vector / Entrada:** Campo `website` del formulario de comentarios.
- **Diagnóstico:** El valor introducido por el usuario aparece dentro de un manejador de eventos HTML.

```html
<a id="author"
   href="..."
   onclick="var tracker={track(){}};tracker.track('INPUT');">
    Nombre
</a>
```

El servidor aplica codificación HTML y escape de determinados caracteres JavaScript.

- **Causa de la vulnerabilidad:** Protección insuficiente de contextos anidados.

El parser HTML interpreta las entidades presentes en los atributos antes de que el motor JavaScript procese el contenido del manejador de eventos.

- **Conceptos estudiados:**
    - Manejadores de eventos inline.
    - Entidades HTML.
    - Escape JavaScript.
    - Orden de interpretación del navegador.
    - Contextos anidados.
- **Mitigación:** Evitar los manejadores de eventos inline construidos mediante datos no confiables. Utilizar `addEventListener()` y separar los datos de la lógica ejecutable.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-onclick-event-angle-brackets-double-quotes-html-encoded-single-quotes-backslash-escaped)

---

### 21. XSS reflejado en una plantilla literal JavaScript

- **Estado:** Resuelto.
- **Vector / Entrada:** Parámetro GET `search`.
- **Diagnóstico:** La entrada se incorpora dentro de una plantilla literal de JavaScript delimitada mediante backticks. Los caracteres especiales reciben tratamientos de escape Unicode.
- **Causa de la vulnerabilidad:** La aplicación no neutraliza adecuadamente la interpretación de expresiones dentro de las plantillas literales.

**Ejemplo de interpolación:**

```javascript
const numero = 10;
const mensaje = `Resultado: ${numero * 2}`;
```

JavaScript evalúa automáticamente la expresión contenida dentro de `${...}`.

- **Payload:**

```javascript
${alert(1)}
```

- **Conceptos estudiados:**
    - Template literals.
    - Interpolación de expresiones.
    - Escape Unicode.
    - Diferencias entre cadenas y plantillas literales.
- **Mitigación:** Evitar incorporar datos no confiables dentro de plantillas JavaScript ejecutables.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-template-literal-angle-brackets-single-double-quotes-backslash-backticks-escaped)

---

### 22. Explotación de XSS para robar cookies

- **Estado:** No resuelto.
- **Tipo de vulnerabilidad:** Stored XSS.
- **Vector / Entrada:** Formulario de comentarios.
- **Diagnóstico:** El laboratorio estudia el impacto de XSS sobre las cookies accesibles desde JavaScript.
- **Causa de la vulnerabilidad:** Renderización insegura de contenido generado por usuarios y posible exposición de información de sesión.
- **Conceptos estudiados:**
    - Cookies de sesión.
    - `document.cookie`.
    - HttpOnly.
    - Secure.
    - SameSite.
    - Burp Collaborator.
    - Comunicaciones Out-of-Band.

**Ejemplo de cookie protegida:**

```http
Set-Cookie: session=TOKEN; HttpOnly; Secure; SameSite=Lax
```

HttpOnly impide que JavaScript lea directamente la cookie protegida, aunque el navegador puede continuar enviándola en las solicitudes correspondientes.

- **Limitación encontrada:** No se completó la recepción y verificación de información mediante el servicio externo requerido.
- **Resultado:** Análisis conceptual realizado. No se confirmó una captura exitosa.
- **Mitigación:** Corregir XSS y aplicar atributos de seguridad a las cookies de sesión.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-stealing-cookies)

---

### 23. Explotación de XSS para capturar contraseñas

- **Estado:** No resuelto.
- **Tipo de vulnerabilidad:** Stored XSS.
- **Diagnóstico:** El laboratorio analiza los riesgos asociados con la ejecución de JavaScript no autorizado dentro del origen de una aplicación legítima.
- **Causa de la vulnerabilidad:** Interpretación de contenido controlado por el usuario como código ejecutable.

**Ejemplo de un campo de autenticación:**

```html
<input type="password" name="password">
```

El atributo `type="password"` oculta visualmente los caracteres, pero no constituye un mecanismo criptográfico.

- **Conceptos estudiados:**
    - Manipulación del DOM.
    - Formularios HTML.
    - Gestores de contraseñas.
    - Autocompletado.
    - Manejadores de eventos.
    - Comunicaciones Out-of-Band.
- **Limitación encontrada:** No se completó la explotación práctica.
- **Resultado:** Laboratorio pendiente de validación.
- **Mitigación:** Prevenir XSS y utilizar mecanismos de autenticación resistentes al phishing.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-capturing-passwords)

---

### 24. Explotación de XSS para eludir defensas CSRF

- **Estado:** Resuelto según el registro de PortSwigger.
- **Tipo de vulnerabilidad:** Stored XSS.
- **Vector / Entrada:** Formulario de comentarios.
- **Diagnóstico:** Se estudió la relación entre la ejecución de JavaScript dentro del origen de una aplicación y las operaciones protegidas mediante tokens CSRF.
- **Causa de la vulnerabilidad:** XSS puede comprometer el modelo de confianza utilizado por las defensas CSRF.

**Ejemplo de petición protegida mediante CSRF:**

```http
POST /account/update HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded
Cookie: session=SESSION_TOKEN

email=usuario%40example.com&csrf=CSRF_TOKEN
```

La cookie permite asociar la petición con una sesión autenticada. El token CSRF ayuda a impedir que el servidor acepte solicitudes falsificadas.

- **Conceptos estudiados:**
    - Fetch API.
    - XMLHttpRequest.
    - Métodos GET y POST.
    - Cookies de sesión.
    - Same-Origin Policy.
    - Tokens CSRF.
- **Resultado:** Laboratorio marcado como resuelto. No se conserva el registro completo del procedimiento.
- **Mitigación:** Corregir XSS, validar los tokens CSRF y considerar la reautenticación para operaciones sensibles.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-perform-csrf)

---

### 29. XSS reflejado protegido por CSP estricta con Dangling Markup Injection

- **Estado:** No resuelto.
- **Vector / Entrada:** Parámetro `email` de la página de cuenta.
- **Diagnóstico:** Inicialmente se analizaron los formularios de comentarios. Posteriormente, el análisis se trasladó al formulario de modificación de correo electrónico.

**Formulario analizado:**

```html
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
```

El atributo `type="email"` realiza una validación del lado del cliente. Modificar el elemento mediante DevTools altera el DOM local, pero no modifica directamente el servidor.

**Petición HTTP analizada:**

```http
POST /my-account/change-email HTTP/2
Host: LABORATORIO
Cookie: session=SESSION_TOKEN
Content-Type: application/x-www-form-urlencoded

email=hola123%40gmail.com&csrf=CSRF_TOKEN
```

**Respuesta HTTP:**

```http
HTTP/2 302 Found
Location: /my-account?id=wiener
Content-Length: 0
```

**Política CSP observada:**

```http
Content-Security-Policy: default-src 'self'; object-src 'none'; style-src 'self'; script-src 'self'; img-src 'self'; base-uri 'none';
```

- **Causa de la vulnerabilidad:** Codificación contextual insuficiente de datos incorporados al marcado HTML, combinada con una política CSP que no restringe específicamente todos los comportamientos de los formularios.

**Directivas CSP estudiadas:**

| Directiva | Utiliza default-src como respaldo |
| --- | --- |
| script-src | Sí |
| style-src | Sí |
| img-src | Sí |
| connect-src | Sí |
| object-src | Sí |
| font-src | Sí |
| media-src | Sí |
| form-action | No |
| base-uri | No |
| frame-ancestors | No |

La directiva `connect-src` restringe determinadas conexiones realizadas mediante Fetch, XMLHttpRequest y WebSocket.

La directiva `form-action` restringe los destinos de formularios HTML y no utiliza `default-src` como respaldo.

**Conceptos estudiados:**

- Dangling Markup Injection.
- Validación del lado del cliente.
- Manipulación del DOM.
- Content Security Policy.
- Tokens CSRF.
- Formularios HTML.
- Atributos `formaction` y `formmethod`.
- Reglas de respaldo de CSP.

**Ejemplo de política CSP reforzada:**

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self'; object-src 'none'; connect-src 'self'; form-action 'self'; base-uri 'none'; frame-ancestors 'self';
```

- **Resultado:** Se estudió conceptualmente la solución oficial, pero no se completó la explotación práctica.
- **Mitigación:** Aplicar codificación contextual, validar las entradas en el servidor, restringir los destinos de formularios y proteger las operaciones sensibles.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-very-strict-csp-with-dangling-markup-attack)

---

## Nivel Expert

### 25. XSS reflejado con escape del sandbox AngularJS sin cadenas

- **Estado:** Resuelto según el registro de PortSwigger.
- **Vector / Entrada:** Parámetro GET `search`.
- **Contexto:** Expresiones AngularJS.
- **Diagnóstico:** La aplicación incorpora entradas controladas por el usuario dentro de un contexto de evaluación de expresiones, aplicando restricciones sobre determinadas cadenas y funciones.
- **Causa de la vulnerabilidad:** Interpretación insegura de datos como expresiones de plantillas del lado del cliente.

**Ejemplo de una expresión AngularJS:**

```html
<div ng-app>
    {{ 5 + 5 }}
</div>
```

- **Conceptos estudiados:**
    - Client-Side Template Injection.
    - Sandbox de AngularJS.
    - Objetos JavaScript.
    - Propiedades.
    - Prototipos.
    - Evaluación dinámica.
- **Resultado:** Laboratorio marcado como resuelto. No se conserva el procedimiento original completo.
- **Mitigación:** Separar los datos de las expresiones ejecutables y eliminar dependencias obsoletas.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-without-strings)

---

### 26. XSS reflejado con escape del sandbox AngularJS y CSP

- **Estado:** Resuelto según el registro de PortSwigger.
- **Vector / Entrada:** Parámetro GET `search`.
- **Contexto:** AngularJS bajo una política CSP.
- **Diagnóstico:** La aplicación utiliza AngularJS para interpretar expresiones dentro del documento y aplica una política CSP restrictiva.
- **Causa de la vulnerabilidad:** Evaluación insegura de datos mediante un framework autorizado por la política de seguridad.

**Ejemplo de política CSP:**

```http
Content-Security-Policy: default-src 'self'; script-src 'self';
```

La directiva `script-src 'self'` permite cargar scripts del mismo origen, pero no garantiza que dichos scripts procesen correctamente las entradas no confiables.

- **Conceptos estudiados:**
    - AngularJS.
    - Client-Side Template Injection.
    - Eventos del navegador.
    - Content Security Policy.
    - Limitaciones de los sandboxes.
- **Resultado:** Laboratorio marcado como resuelto. El procedimiento original detallado queda pendiente de documentación.
- **Mitigación:** Corregir la interpretación insegura de plantillas y utilizar CSP como mecanismo de defensa en profundidad.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-and-csp)

---

### 27. XSS reflejado con manejadores de eventos y href bloqueados

- **Estado:** Resuelto según el registro de PortSwigger.
- **Vector / Entrada:** Parámetro GET `search`.
- **Diagnóstico:** La aplicación implementa restricciones sobre manejadores de eventos HTML y atributos `href`, pero permite determinados elementos de marcado SVG.
- **Causa de la vulnerabilidad:** Filtrado incompleto de las posibilidades de interpretación del marcado SVG.

**Ejemplo de marcado SVG legítimo:**

```html
<svg width="200" height="100">
    <circle cx="50" cy="50" r="30" fill="blue"/>
</svg>
```

- **Conceptos estudiados:**
    - SVG.
    - Espacios de nombres.
    - Atributos dinámicos.
    - Animaciones.
    - Limitaciones de las listas negras.
- **Resultado:** Laboratorio marcado como resuelto. No se conserva el registro completo de las pruebas originales.
- **Mitigación:** Restringir el marcado SVG permitido y utilizar bibliotecas de sanitización mantenidas.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-event-handlers-and-href-attributes-blocked)

---

### 28. XSS reflejado en URL JavaScript con algunos caracteres bloqueados

- **Estado:** Resuelto.
- **Vector / Entrada:** Datos de la URL incorporados al enlace `Back to Blog`.
- **Diagnóstico:** Durante la inspección del código fuente se identificó un enlace que utiliza el esquema `javascript:`.

**Fragmento analizado:**

```html
<a href="javascript:fetch('/analytics', {method:'post',body:'/post%3fpostId%3d5'}).finally(_ => window.location = '/')">
    Back to Blog
</a>
```

El código realiza una petición POST hacia `/analytics` y posteriormente modifica la ubicación del navegador.

Se analizaron las restricciones aplicadas a las comillas, los paréntesis y otros caracteres especiales.

- **Causa de la vulnerabilidad:** Incorporación insegura de datos controlados por el usuario dentro de código JavaScript ubicado en un atributo HTML.

**Conceptos estudiados:**

- Esquema `javascript:`.
- Fetch API.
- Promesas.
- Método `finally()`.
- Funciones flecha.
- Sentencia `throw`.
- Manejador `window.onerror`.
- Operador coma.
- Comentarios como separadores.
- Coerción implícita de tipos.
- Método `toString()`.

**Ejemplo de función flecha:**

```javascript
const duplicar = numero => {
    return numero * 2;
};
```

**Ejemplo de lanzamiento de excepciones:**

```javascript
try {
    throw 1337;
} catch (error) {
    console.log(error);
}
```

La sentencia `throw` lanza una excepción deliberadamente. No representa necesariamente un error de sintaxis.

**Ejemplo de comentarios como separadores:**

```javascript
let/**/numero = 10;
```

**Ejemplo de coerción implícita de tipos:**

```javascript
const objeto = {
    toString() {
        return "50";
    }
};

let resultado = objeto + 10;

console.log(resultado);
console.log(typeof resultado);
```

**Resultado:**

```text
5010
string
```

JavaScript convierte el objeto en un valor primitivo y posteriormente realiza una concatenación.

- **Resultado del laboratorio:** Se analizó la solución oficial y se reforzaron los mecanismos de JavaScript mediante ejercicios independientes.
- **Mitigación:** Evitar URL JavaScript construidas mediante entradas no confiables y utilizar mecanismos seguros de navegación.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-url-some-characters-blocked)

---

### 30. XSS reflejado protegido por CSP con bypass CSP

- **Estado:** Resuelto.
- **Vector / Entrada:** Parámetros GET `search` y `token`.
- **Diagnóstico:** Durante las pruebas se observó que el navegador bloqueaba la ejecución de scripts inline y generaba automáticamente reportes de infracciones CSP.

Inicialmente se confundió la petición POST del reporte con la petición original de búsqueda. Posteriormente se identificó que corresponden a operaciones HTTP diferentes.

**Petición HTTP capturada:**

```http
POST /csp-report?token= HTTP/2
Host: LABORATORIO
Content-Type: application/csp-report
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: no-cors
Sec-Fetch-Dest: report
```

**Cuerpo JSON:**

```json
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
```

**Respuesta HTTP observada:**

```http
HTTP/2 200 OK
Content-Security-Policy: default-src 'self'; object-src 'none'; script-src 'self'; style-src 'self'; report-uri /csp-report?token=
X-Frame-Options: SAMEORIGIN
Content-Length: 0
```

- **Causa de la vulnerabilidad:** Construcción insegura de la cabecera CSP mediante información controlada por el usuario, comprometiendo la integridad de la propia política de seguridad.

**Interpretación del reporte CSP:**

| Campo | Función |
| --- | --- |
| document-uri | Documento donde ocurrió la infracción |
| violated-directive | Directiva infringida |
| effective-directive | Directiva efectiva aplicada |
| original-policy | Política CSP original |
| disposition | Modo de aplicación de la política |
| blocked-uri | Recurso o comportamiento infractor |
| line-number | Línea asociada a la infracción |
| column-number | Columna asociada a la infracción |
| status-code | Estado HTTP del documento |
| script-sample | Muestra del código, cuando está disponible |

**Diferencias entre Enforce y Report-Only:**

| Comportamiento | Enforce | Report-Only |
| --- | --- | --- |
| Detecta infracciones | Sí | Sí |
| Puede generar reportes | Sí | Sí |
| Bloquea según la política | Sí | No |

El valor `blocked-uri: inline` no demuestra por sí solo que el código haya sido bloqueado. Es necesario comprobar el valor de `disposition`.

Un código HTTP `200 OK` tampoco demuestra que un script se haya ejecutado correctamente.

**Conceptos estudiados:**

- Content Security Policy.
- Directiva `report-uri`.
- Directiva `script-src-elem`.
- Expresión `unsafe-inline`.
- Reportes JSON.
- Estructura HTTP.
- Cabeceras y cuerpo HTTP.
- Enforce y Report-Only.

- **Resultado:** Laboratorio marcado como resuelto y análisis mediante peticiones HTTP y reportes CSP.
- **Mitigación:** Construir las cabeceras de seguridad mediante configuraciones confiables, impedir que las entradas de usuario modifiquen las directivas y corregir la vulnerabilidad XSS subyacente.
- **Referencia:** [Laboratorio oficial](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-csp-bypass)

---

## Conocimientos adquiridos

### Vulnerabilidades web

- Reflected XSS.
- Stored XSS.
- DOM-based XSS.
- Reflected DOM XSS.
- Stored DOM XSS.
- HTML Injection.
- Client-Side Template Injection.
- Dangling Markup Injection.

### JavaScript y DOM

- Sources y sinks.
- `document.write()`.
- `innerHTML`.
- `textContent`.
- `eval()`.
- `location.search`.
- `location.hash`.
- `decodeURIComponent()`.
- Eventos del navegador.
- Funciones flecha.
- Template literals.
- Manejo de excepciones.
- Coerción implícita de tipos.
- Manipulación dinámica del DOM.
- Fetch API.
- XMLHttpRequest.

### HTTP y codificación

- Métodos HTTP.
- Estructura de peticiones HTTP.
- Estructura de respuestas HTTP.
- Cabeceras y cuerpo HTTP.
- Parámetros URL.
- Content-Type.
- Accept.
- Códigos de estado HTTP.
- Codificación HTML.
- Codificación URL.
- Escape JavaScript.
- Codificación contextual.
- Sanitización.
- Validación de entradas.

### Mecanismos de seguridad

- Content Security Policy.
- Tokens CSRF.
- Same-Origin Policy.
- HttpOnly.
- Secure.
- SameSite.
- X-Frame-Options.
- Reportes de infracciones CSP.
- Enforce.
- Report-Only.
- Validación del lado del servidor.
- Limitaciones de los filtros basados en listas negras.

---

## Herramientas utilizadas

| Herramienta | Finalidad |
| --- | --- |
| Burp Suite Community Edition | Análisis de seguridad web |
| Burp Proxy | Interceptación de tráfico HTTP |
| Burp Repeater | Análisis manual de peticiones |
| Burp Intruder | Pruebas automatizadas de entradas |
| Browser Developer Tools | Inspección de HTML, JavaScript y DOM |
| PortSwigger Exploit Server | Entorno de pruebas autorizado |
| PortSwigger Web Security Academy | Plataforma educativa |

---

## Limitaciones y trabajo pendiente

Los siguientes laboratorios no fueron completados:

- Laboratorio 22: Exploiting cross-site scripting to steal cookies.
- Laboratorio 23: Exploiting cross-site scripting to capture passwords.
- Laboratorio 29: Reflected XSS protected by very strict CSP, with dangling markup attack.

Durante algunos ejercicios se identificaron limitaciones relacionadas con la recepción de comunicaciones externas y la disponibilidad de herramientas.

No se verificó individualmente que los tres laboratorios pendientes requirieran Burp Suite Professional.

Algunos laboratorios fueron resueltos mediante análisis independiente y otros con apoyo de las soluciones oficiales.

El estado de resolución no implica necesariamente que todo el procedimiento se haya realizado de manera autónoma.

Los identificadores de sesión y tokens CSRF presentes en los ejemplos han sido reemplazados por valores genéricos.

---

## Conclusiones

El desarrollo de estos laboratorios permitió comprender que Cross-Site Scripting no se limita a la inyección directa de etiquetas script.

La identificación de vulnerabilidades requiere analizar el contexto de salida, los mecanismos de codificación, los flujos de datos entre sources y sinks y las diferentes etapas de interpretación realizadas por el navegador.

También se estudió que mecanismos como Content Security Policy, los tokens CSRF y los atributos de seguridad de las cookies constituyen capas complementarias de protección, pero no sustituyen el desarrollo seguro ni la corrección de las vulnerabilidades subyacentes.

La siguiente etapa de formación estará orientada a la prevención, mitigación y corrección de vulnerabilidades web, complementando los conocimientos ofensivos con capacidades defensivas.

---

## Aviso legal

Este repositorio tiene fines exclusivamente educativos y de formación profesional en ciberseguridad.

Los análisis y pruebas documentados corresponden a entornos autorizados de PortSwigger Web Security Academy.

No se realizaron pruebas contra sistemas de terceros sin autorización.

---

**Plataforma:** [PortSwigger Web Security Academy](https://portswigger.net/web-security)

**Categoría:** Web Application Security

**Área de estudio:** Penetration Testing / Red Team / Purple Team

