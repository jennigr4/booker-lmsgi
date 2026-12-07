# Memoria Descriptiva del Proyecto Booker



## Plantilla resumen: Ficha técnica del proyecto


| Campo | Respuesta |
| **Nombre y eslogan** | Booker - "Tu catálogo literario, organizado y accesible." |
| **Descripción en una frase** | Un catálogo web para organizar, consultar y comparar información de libros y autores. |
| **Público objetivo** | Lectores habituales, estudiantes y amantes de la literatura clásica. |
| **Objetivo principal** | Informar sobre libros y autores. |
| **Menú principal** | Inicio, Catálogo, Autores, Géneros, Primeros Pasos. |
| **Las 10 páginas** | Inicio, Catálogo, Autores, Géneros, Primeros Pasos, 3 fichas de libros y 3 fichas de autores. |
| **Funcionalidades imprescindibles** | Navegación funcional, tabla de catálogo, fichas de detalle. |
| **Datos JSON / XML / RSS** | JSON para los datos de los libros, XML para la estructura jerárquica. |
| **Paleta y tipografías** | Beige, Azul oscuro, Morado, Naranja; Merriweather y Open Sans. |
| **Estructura de carpetas** | `docs/`, `evidencias/`, `img/`, y los archivos HTML en la raíz. |





## Bloque A. Identidad y propósito del sitio



**1. ¿Cuál es el nombre de tu sitio web y por qué lo has elegido? Propón también un eslogan de máximo 10 palabras.**

El sitio se llama "Booker". He elegido este nombre porque es corto, fácil de recordar y está directamente relacionado con el mundo de los libros en inglés. **Eslogan:** "Tu catálogo literario, organizado y accesible."



**2. Describe en 3–4 frases qué es tu web, como si se lo explicaras a alguien que no conoce el tema.**

Booker es un catálogo web para organizar y gestionar información sobre libros. En la página, los usuarios pueden consultar fichas detalladas de cada obra (título, autor, sinopsis, etc.) y explorar la información clasificada por autores y géneros literarios. Además, la web cuenta con una guía de primeros pasos para ayudar a los lectores que no están familiarizados con el mundo de la lectura.



**3. ¿Qué problema, necesidad o curiosidad resuelve tu sitio? ¿Por qué merece existir?**

Resuelve el problema de la dispersión de información que sufren los lectores al buscar un nuevo libro, facilitando la decisión de qué leer. Merece existir porque centraliza los datos clave de un libro y los presenta de forma estructurada y fácil de filtrar, ahorrando tiempo al usuario frente a una búsqueda tradicional en internet.



**4. ¿Cuál es el objetivo principal de la web (informar, enseñar, vender, inscribir, comparar, entretener...)? Indica además dos objetivos secundarios.**

El objetivo principal es **informar** sobre libros y autores. Los objetivos secundarios son **enseñar** a los principiantes mediante la página "primeros_pasos.html" y **comparar** diferentes obras a través de la tabla del catálogo.



**5. ¿Qué quieres que haga un visitante en los primeros 30 segundos? ¿Qué acción final esperas de él?**

En los primeros 30 segundos, quiero que el visitante explore el menú y haga clic en el catálogo para ver la tabla de los 3 libros. La acción final que espero es que el usuario acceda a la ficha detallada de un libro y lea su sinopsis para decidirse a leerlo.



**6. ¿Qué te diferencia de otras webs sobre el mismo tema? Cita al menos dos webs similares y qué mejorarías.**

Me diferencio por mi enfoque en la accesibilidad y el uso de diferentes formatos (JSON, XML) para mantener la información intacta. Webs similares son "Goodreads" y "Lecturalia". A "Goodreads" le mejoraría la limpieza de su interfaz, ya que está muy saturada y a "Lecturalia" le añadiría un sistema de filtros más rápido en su catálogo principal.



**7. ¿Quién es el responsable del sitio y cómo se presenta?**

El responsable es un proyecto académico (Booker Studio). Se presenta en el pie de página mediante un aviso de derechos de autor y un enlace a la página de inicio para que el usuario siempre sepa quién gestiona la web.



**8. ¿Qué tono de comunicación usarás? Justifícalo.**

Usaré un tono **cercano, culto y formal**. Lo justifico porque el público objetivo son lectores (que buscan información fiable y bien redactada) pero que a la vez buscan una experiencia agradable y amigable que les motive a leer.

## Bloque B. Público objetivo



**9. Describe a tu usuario tipo (persona ficticia): edad, profesión, conocimientos previos del tema, dispositivo que usa y para qué visitaría la web.**

- **Nombre:** Laura

- **Edad:** 28 años

- **Profesión:** Profesora de secundaria.

- **Conocimientos previos:** Nivel cultural medio. Lee unos 15 libros al año, pero no es una experta en literatura clásica.

- **Dispositivo:** Usa principalmente el móvil en sus ratos libres (transporte público, sofá).

- **Propósito:** Visitaría la web para buscar su próxima lectura, consultar sinopsis rápidamente y ver recomendaciones por género.



**10. Describe un segundo perfil de usuario distinto al primero.**

**Andrés, 65 años, jubilado y amante de la literatura clásica.** Prefiere usar el ordenador de sobremesa. Tiene problemas leves de vista (necesita letra grande y buen contraste). Visita la web para buscar información profunda sobre autores clásicos y sus obras, y valora mucho la claridad de los textos.



**11. ¿Qué dudas o preguntas tendrá este usuario al llegar? Escribe al menos 5.**

1. ¿Cuántos libros tiene el catálogo actualmente?

2. ¿Cómo puedo saber de qué trata "El Quijote" sin comprarlo?

3. ¿Quién es el autor de "1984"?

4. ¿Hay libros en otros idiomas o solo en español?

5. ¿Cómo se organiza la web si soy nuevo y no sé por dónde empezar?



**12. ¿Qué necesidades de accesibilidad debes considerar?**

Debo considerar la baja visión (usando colores con alto contraste y tipografía grande), el daltonismo (no usar solo el color rojo/verde para indicar errores en formularios), la navegación con teclado (asegurando que los menús se puedan usar con la tecla Tab) y los lectores de pantalla (incluyendo textos alternativos `alt` en las imágenes de las portadas). Para conexiones lentas, optimizaré el peso de las imágenes.



**13. ¿En qué idioma(s) estará la web? ¿Qué implica para el atributo `lang` y el contenido?**

La web estará en español. Implica que la etiqueta principal será `<html lang="es">`, y todo el contenido estará redactado en un español correcto y accesible, sin abreviaturas confusas.



**14. ¿Se usará más desde móvil o desde ordenador? ¿Qué cambia en tu diseño por ello?**

Se usará más desde el móvil (aproximadamente un 70%). Cambia que el diseño debe ser *responsive*: el menú superior se transformará en un menú de hamburguesa, y las tablas (como la del catálogo) deberán poder desplazarse horizontalmente o adaptarse para no romper la pantalla.

## Bloque C. Contenidos y las 10 páginas



**15. Lista las 10 páginas (o más) con nombre de archivo, título visible y objetivo de cada una en una frase.**

1. `index.html` - **Inicio**: Presentar el proyecto Booker y guiar al usuario hacia el catálogo.

2. `catalogo.html` - **Catálogo de Libros**: Mostrar una tabla comparativa con los libros disponibles.

3. `autores.html` - **Autores**: Listar los autores registrados y enlazar a sus biografías.

4. `generos.html` - **Géneros Literarios**: Clasificar los libros por temática para facilitar la búsqueda.

5. `libro.html` - **Ficha: El Quijote**: Mostrar los detalles y la sinopsis de esta obra concreta.

6. `libro2.html` - **Ficha: Cien años de soledad**: Detallar la información de esta obra.

7. `libro3.html` - **Ficha: 1984**: Detallar la información de esta obra.

8. `cervantes.html` - **Ficha Autor: Cervantes**: Presentar la biografía e inspiración del autor.

9. `marquez.html` - **Ficha Autor: García Márquez**: Presentar la biografía e inspiración del autor.

10. `orwell.html` - **Ficha Autor: George Orwell**: Presentar la biografía e inspiración del autor.

11. `primeros_pasos.html` - **Guía para principiantes**: Enseñar conceptos clave del mundo literario.



**16. Para cada página indica: ¿qué información concreta contiene? ¿Qué imágenes, tabla, formulario o recurso incluye?**

*   `catalogo.html`: Contiene una tabla HTML con las columnas Título, Autor, Género y Año. No lleva imágenes para que sea más limpia.

*   `libro.html` (y libro2, libro3): Contiene texto sobre la sinopsis, el año y el ISBN. Incluye una imagen de la portada (ej. `quijote.png`).

*   `autores.html`: Contiene una lista de nombres. Incluye enlaces a las fichas individuales.

*   `primeros_pasos.html`: Contiene textos explicativos. Incluye la imagen `booker.png` con texto alternativo.



**17. ¿Qué página es la entidad central del proyecto (equivalente a la «ficha de obra» de KDP) y qué datos tiene su ficha?**

La entidad central es la **ficha del libro** (representada en `libro.html`, `libro2.html` y `libro3.html`). Su ficha contiene los siguientes datos: Título, ISBN, Autor (con enlace a su ficha), Género, Año de publicación, Idioma, Número de páginas, Sinopsis y una imagen de la portada.



**18. ¿Qué páginas son de listado/catálogo y cuáles de detalle? ¿Cómo se enlazan entre sí?**

*   **Listado/Catálogo**: `catalogo.html`, `autores.html` y `generos.html`.

*   **Detalle**: `libro.html` (y sus variantes) y `cervantes.html` (y sus variantes).

*   **Enlace**: Desde la tabla de `catalogo.html`, el título de cada libro es un enlace que lleva a su ficha de detalle. Desde `autores.html`, el nombre del autor enlaza a su biografía.



**19. ¿Hay contenido que se repite en varias páginas (cabecera, pie, menú)? ¿Cuál será igual en todas?**

Sí. En todas las páginas se repite el `<header>` (que contiene el título "Booker" y el menú de navegación principal) y el `<footer>` (que contiene el aviso de copyright y el enlace al inicio). El menú será idéntico en todas para no perder al usuario.



**20. ¿Qué textos redactarás tú y cuáles necesitan fuentes externas? Anota las fuentes previstas y sus licencias.**

Los textos de presentación y las guías de `primeros_pasos.html` los redactaré yo. Las sinopsis de los libros y las biografías de los autores se extraerán de fuentes externas (como Wikipedia o páginas editoriales) y se citarán debidamente. Las imágenes de las portadas y los autores se usarán bajo licencia de dominio público o *fair use* educativo.



**21. ¿De dónde obtendrás las imágenes (propias, licencia libre, generadas con IA)? ¿Cómo las citarás?**

Las imágenes actuales (`quijote.png`, `cervantes.png`, etc.) se han extraído de internet. Para la entrega final, se citarán en el pie de la página correspondiente indicando su origen, o se sustituirán por imágenes de licencia libre (como las de Wikimedia Commons).



**22. ¿Qué contenido es estático (cambia raramente) y cuál es dinámico o de datos (irá en JSON)?**

El contenido estático son los textos de la página de inicio y la guía de primeros pasos. El contenido dinámico (o de datos) son los datos de los libros (título, autor, ISBN, etc.), que en un futuro se cargarán desde un archivo `data.json` para no tener que editar el HTML cada vez que se añada un libro.



**23. ¿Qué información debe estar siempre visible (contacto, aviso legal, autoría, fecha de actualización)?**

En el pie de página siempre debe estar visible el aviso de copyright (© Proyecto Booker 2026), el nombre del creador del sitio y un correo de contacto ficticio para soporte.



**24. Haz un esquema en forma de lista jerárquica de los títulos h1, h2 y h3 de al menos dos páginas.**

**Página `libro.html` (Ficha):**

*   `h1`: El Quijote

*   `h2`: Sinopsis

*   `h2`: Detalles de la obra

*   `h3`: Datos técnicos (Año, Páginas, ISBN)

*   `h3`: Sobre el autor



**Página `catalogo.html` (Listado):**

*   `h1`: Catálogo de Libros

*   `h2`: Lista completa

*   `h2`: Filtros de búsqueda



## Bloque D. Menú de navegación



**25. Escribe el menú principal definitivo: etiquetas exactas, orden y página a la que lleva cada una. Máximo 7 elementos en el primer nivel.**

1. **Inicio** → `index.html`

2. **Catálogo** → `catalogo.html`

3. **Autores** → `autores.html`

4. **Géneros** → `generos.html`

5. **Primeros Pasos** → `primeros_pasos.html`



**26. ¿Por qué has elegido ese orden? ¿Qué criterio sigues (importancia, flujo del usuario, frecuencia de uso)?**

Sigo un criterio de flujo del usuario: primero el Inicio (para saber dónde está), luego el Catálogo (el corazón del proyecto y lo más buscado), después las opciones de exploración (Autores y Géneros) y finalmente una sección de ayuda (Primeros Pasos) para los nuevos usuarios.



**27. ¿Habrá submenús o menús secundarios? ¿Qué páginas agrupan y por qué?**

No habrá submenús en el menú principal para mantenerlo limpio. Las páginas de detalle (fichas de libros y autores) se consideran menús secundarios a los que se accede haciendo clic desde el catálogo o la lista de autores.



**28. ¿Cómo sabrá el usuario en qué página está? (estado activo del enlace, migas de pan, título destacado).**

Se utilizará el atributo `aria-current="page"` en el enlace del menú correspondiente a la página activa, lo que además de estilos CSS (como un subrayado o color diferente) ayuda a los lectores de pantalla a saber dónde están. También el título principal (`h1`) de cada página será diferente y descriptivo.



**29. ¿Cómo volverá al inicio desde cualquier página? ¿El logotipo/nombre será un enlace?**

Sí, el nombre "Booker" en la cabecera (header) será un enlace a `index.html` en todas las páginas. Además, el pie de página incluirá un enlace de "Volver al inicio".



**30. ¿Qué elementos tendrá el pie de página (enlaces secundarios, contacto, aviso legal, RSS)?**

Tendrá el aviso de copyright (© 2026), el nombre del autor del proyecto, un enlace de contacto ficticio y enlaces rápidos a las secciones principales.



**31. ¿Cómo se comportará el menú en móvil (hamburguesa, desplegable, apilado)? Haz un boceto en papel o herramienta digital y adjúntalo.**

En móvil, el menú se ocultará y aparecerá un icono de "hamburguesa" (tres líneas). Al pulsarlo, se desplegará un menú vertical con las opciones. *(Se adjuntará boceto en la carpeta de evidencias)*.



**32. ¿Cómo se podrá usar el menú solo con teclado? ¿Habrá enlace «Saltar al contenido»?**

Sí, se podrá navegar con la tecla `Tab`. El primer enlace de la página será "Saltar al contenido" (`<a href="#main">`), que estará oculto visualmente pero aparecerá al pulsar Tab, permitiendo al usuario saltarse el menú y ir directo al texto principal.



**33. Dibuja el mapa del sitio (sitemap) en forma de árbol.**

*(Se adjuntará imagen del mapa del sitio en la carpeta de evidencias)*.

Inicio → Catálogo → Fichas de Libros

     → Autores → Fichas de Autores

     → Géneros

     → Primeros Pasos



**34. ¿Las etiquetas del menú son comprensibles para alguien ajeno al tema? Pide a una persona que las lea y anota su interpretación.**

Sí. He preguntado a un familiar y ha entendido perfectamente que "Catálogo" es donde están los libros y "Autores" donde están los escritores. "Primeros Pasos" le ha quedado claro que es una guía para novatos.



**35. Marca en tu mapa cuántos clics hacen falta para llegar a cualquier página. ¿Alguna requiere más de 3?**

Ninguna requiere más de 2 clics. Desde el inicio, todas las páginas principales están a 1 clic. Las fichas de detalle están a 2 clics (Inicio → Catálogo → Ficha del libro).

## Bloque E. Funcionalidades



**36. Enumera todas las funcionalidades que tendrá la web en tres grupos: imprescindibles, deseables y opcionales (priorización MoSCoW).**

*   **Imprescindibles (Must have):** Navegación principal (menú), Tabla comparativa en el catálogo, Fichas de detalle de libros y autores, Formulario de contacto.

*   **Deseables (Should have):** Buscador de libros por título en el catálogo, Filtro por género.

*   **Opcionales (Could have):** Modo oscuro (Dark mode), Sistema de valoración con estrellas.



**37. Para cada funcionalidad escribe: nombre, qué hace, en qué página aparece, qué datos necesita y qué tecnología usará.**

*   **Tabla de Catálogo:** Muestra los libros de forma comparativa. Aparece en `catalogo.html`. Necesita Título, Autor, Género y Año. Usa HTML (`<table>`).

*   **Buscador:** Filtra los libros en tiempo real. Aparece en `catalogo.html`. Necesita el texto introducido por el usuario. Usa JavaScript.

*   **Formulario de contacto:** Permite enviar dudas o sugerencias. Aparece en `index.html`. Necesita Nombre, Email y Mensaje. Usa HTML (`<form>`) y validación JS.



**38. Formulario: ¿Qué tipo es? Lista cada campo con su etiqueta, tipo de input, si es obligatorio y su validación.**

El formulario será de **contacto**. Sus campos son:

*   **Nombre:** `<input type="text">`. Obligatorio. Validación: mínimo 2 caracteres.

*   **Correo electrónico:** `<input type="email">`. Obligatorio. Validación: debe contener un `@` y un dominio.

*   **Mensaje:** `<textarea>`. Obligatorio. Validación: mínimo 10 caracteres.



**39. Formulario: ¿Qué mensaje verá el usuario si falta un dato o se envía correctamente? Redacta los mensajes.**

*   **Error (falta nombre):** "Por favor, introduce tu nombre para que sepamos quién eres."

*   **Error (email incorrecto):** "El correo electrónico no es válido. Asegúrate de incluir una @."

*   **Éxito:** "¡Gracias por contactar con Booker! Te responderemos lo antes posible."



**40. JavaScript: ¿Qué interacción implementarás? Describe paso a paso qué hace el usuario y cómo responde la página.**

Implementaré un **Buscador en el catálogo**.

*   **Paso a paso:** El usuario entra en `catalogo.html` y escribe "Quijote" en la barra de búsqueda. La página, sin recargarse, oculta las filas de la tabla que no contienen la palabra "Quijote", mostrando solo el libro que coincide.



**41. JSON: ¿Qué información se cargará desde el archivo JSON? Escribe un ejemplo de 2 registros con todos sus campos.**

Se cargará la información de los libros para mostrarla en el catálogo o en las fichas.

```json

[
  {
    "id": 1,
    "titulo": "El Quijote",
    "autor": "Miguel de Cervantes",
    "genero": "Novela",
    "año": 1605,
    "isbn": "978-84-376-0494-7"
  },
  {
    "id": 2,
    "titulo": "1984",
    "autor": "George Orwell",
    "genero": "Ciencia Ficción",
    "año": 1949,
    "isbn": "978-84-9759-614-3"
  }
]
```


## Bloque F. Diseño visual y experiencia



**49. Propón una paleta de 4–5 colores con su código hexadecimal y el uso de cada uno (fondo, texto, enlace, botón, acento).**

*   **#F4F1EA (Beige claro):** Fondo principal de la web (simula el papel de un libro).

*   **#2C3E50 (Azul oscuro/Grisáceo):** Texto principal y títulos (alto contraste).

*   **#8E44AD (Morado):** Color de acento para enlaces y detalles.

*   **#D35400 (Naranja oscuro):** Botones principales y estados "hover".

*   **#FFFFFF (Blanco):** Fondo de las tarjetas y tablas para resaltar sobre el beige.



**50. ¿Qué tipografías usarás (máximo 2) y qué tamaños para h1, h2, texto y menú?**

*   **Tipografía para títulos:** *Merriweather* (Serif, evoca a la literatura clásica).

*   **Tipografía para texto y menú:** *Open Sans* (Sans-serif, muy legible en pantallas).

*   **Tamaños:** `h1`: 2.5rem (40px), `h2`: 1.8rem (28px), Texto: 1rem (16px), Menú: 1.1rem (18px).



**51. Comprueba el contraste de tu texto y fondo con una herramienta de contraste. Anota la proporción obtenida (mínimo 4,5:1).**

Utilizando la herramienta WebAIM Contrast Checker, el contraste entre el texto `#2C3E50` y el fondo `#F4F1EA` es de **9.1:1**, lo cual supera ampliamente el mínimo exigido de 4.5:1 (Nivel AA), garantizando una excelente legibilidad.



**52. ¿Qué emociones o ideas quiere transmitir el diseño? Aporta tres referencias visuales (webs que te inspiren) y qué tomarías de cada una.**

Quiere transmitir tranquilidad, cultura y orden. 

*   *Referencia 1 (Goodreads):* Tomaría la idea de las portadas destacadas en la página de inicio.

*   *Referencia 2 (Penguin Random House):* Tomaría la limpieza de sus tipografías Serif para los títulos.

*   *Referencia 3 (Notion):* Tomaría la simplicidad y el uso de mucho espacio en blanco para no saturar al usuario.



**53. Dibuja un wireframe de la página de inicio en versión móvil y en versión ordenador (cabecera, menú, contenido, pie).**

*(Se adjuntan las imágenes de los bocetos en la carpeta `evidencias/`)*. 

*   **Ordenador:** Menú horizontal superior, gran imagen principal, una cuadrícula de 3 columnas con los últimos libros añadidos y pie de página ancho.

*   **Móvil:** Menú de hamburguesa, imagen principal adaptada al ancho, libros en una sola columna (apilados) y pie de página vertical.



**54. ¿Cómo se verán los botones y enlaces en estados normal, al pasar el ratón y con el foco del teclado?**

*   **Normal:** Fondo naranja (#D35400), texto blanco, sin subrayado.

*   **Hover (pasar el ratón):** El fondo se oscurece ligeramente y aparece un subrayado.

*   **Focus (foco del teclado):** Aparece un contorno (outline) sólido grueso alrededor del botón para que el usuario sepa dónde está al navegar con Tab.



**55. ¿Cómo mantendrás la coherencia visual entre las 10 páginas (hoja de estilos única, variables CSS)?**

Utilizando un único archivo CSS externo (`styles.css`) enlazado en todas las páginas HTML, y definiendo variables CSS (en `:root`) para los colores y las fuentes, de modo que si cambio un color, se cambie en toda la web automáticamente.



---



## Bloque G. Organización técnica y planificación



**56. Dibuja el árbol de carpetas definitivo y explica el criterio de nombres de archivo.**

```text

/booker

│── index.html

│── catalogo.html

│── autores.html

│── ... (resto de páginas HTML)

├── css/

│   └── styles.css

├── js/

│   └── script.js

├── img/

│   └── (todas las imágenes .png)

├── data/

│   └── libros.json

├── docs/

│   └── memoria-proyecto.md

└── evidencias/

   └── ia/ (capturas de Gemini/Copilot)
```

## Bloque H. Reflexión y autoevaluación

**64. ¿Qué parte de tu proyecto está aún poco clara o te preocupa más? ¿Qué decisión necesitas validar con el profesor?**
Me preocupa la organización de archivos (si dejarlos en la raíz o moverlos a carpetas) y si la cantidad de texto en la memoria es la adecuada. Necesito validar si es mejor usar JSON o XML como fuente principal de datos dinámicos.

**65. Si tu web tuviera 100 veces más contenido o visitantes, ¿qué cambiarías en estructura, datos y menú?**
Cambiaría la estructura a una base de datos real (SQL) y usaría un lenguaje de backend (como PHP o Node.js) para generar las páginas dinámicamente. El menú incluiría un buscador avanzado y paginación para no mostrar todos los libros de golpe.

**66. Explica con tus palabras, en 5 líneas, cómo funciona tu página de inicio desde el punto de vista del navegador (HTML, CSS, JS, imágenes).**
El navegador recibe el archivo `index.html` y lee el código de arriba a abajo. Al encontrar la etiqueta `<link>`, descarga el archivo CSS (`styles.css`) y aplica los colores y fuentes. Al llegar a las etiquetas `<img>`, descarga las imágenes de la carpeta `img` y las muestra. Finalmente, si hay un script de JavaScript, lo ejecuta para añadir interactividad, como el menú de hamburguesa en móvil.

**67. Resume tu web en un «elevator pitch» de 60 segundos, que podrás grabar como base del vídeo final.**
"¿Alguna vez has perdido la cuenta de los libros que quieres leer o no recuerdas de qué trataba ese clásico que te recomendaron? Te presento Booker, tu catálogo literario definitivo. En Booker hemos organizado la información de tus libros favoritos para que puedas encontrar sinopsis, datos del autor y comparar obras en cuestión de segundos. Con un diseño limpio, accesible y adaptado a tu móvil, Booker te ayuda a tomar la mejor decisión sobre tu próxima lectura. Descubre, organiza y disfruta del mundo de los libros con Booker. Porque un buen libro merece una buena organización."