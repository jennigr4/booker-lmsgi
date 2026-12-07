# Booker – Gestor de catálogo de libros

## Descripción del proyecto
He creado Booker, una aplicación web para gestionar y organizar la información de un catálogo de libros. Mi objetivo principal es demostrar cómo los datos de un libro (título, autor, sinopsis, etc.) se pueden representar en diferentes formatos y lenguajes de marcas, manteniendo siempre la información intacta y estructurada.

## Justificación
Elegí este tema porque me gusta trabajar con datos ordenados y considero muy útil tener toda la información de un libro bien clasificada. Con Booker, cualquier lector puede filtrar por idioma, género, autor o año, lo que le facilita enormemente la búsqueda de su próxima lectura.

## Información que gestiona el catálogo
Cada libro registrado en Booker contiene los siguientes datos: título, ISBN, autor, género, año de publicación, idioma, número de páginas y sinopsis.

## Formatos utilizados
A lo largo del proyecto he trabajado con varios lenguajes de marcas:
- **HTML:** para estructurar y mostrar los libros en las páginas web.
- **XML:** para representar la jerarquía de los datos mediante elementos y atributos.
- **JSON:** para estructurar la información de forma ligera.
- **CSV:** para visualizar el catálogo como una tabla.
- **Markdown:** para documentar todo el proyecto.


## Entrega 03: Memoria descriptiva, Accesibilidad y Uso de IA

En esta tercera quincena he profundizado en la definición profesional del proyecto y he mejorado significativamente la accesibilidad de mi código HTML.

### Cambios y mejoras que he realizado
1. **Memoria descriptiva:** He redactado la memoria completa (`docs/memoria-proyecto.md`) respondiendo a los 67 puntos de los bloques A-H. He incluido la ficha técnica, el público objetivo, la definición de las 10 páginas, el menú de navegación y las funcionalidades.
2. **Uso de la IA (Gemini y GitHub Copilot):** He utilizado estas herramientas como tutoras para aprender sobre HTML semántico, accesibilidad y estructura. He documentado todo el proceso en mi `evidencias/ia/registro-ia.md` y en las capturas de las actividades IA-1 a IA-10.
3. **Accesibilidad y HTML semántico:**
   - He añadido la etiqueta `<meta name="viewport">` en todas las páginas para que se adapten correctamente a los dispositivos móviles.
   - He mejorado la tabla del catálogo (`catalogo.html`) añadiendo `<caption>` y `<th scope="col">`, y he eliminado el antiguo atributo `border="1"` porque estaba obsoleto.
   - Me he asegurado de que todas las imágenes de las fichas de libros y autores tengan su atributo `alt`.
   - He incluido metadatos (title, description, Open Graph) en las páginas principales.
   - He añadido el enlace "Saltar al contenido" en el `index.html` para mejorar la navegación con teclado.
4. **Organización de carpetas:** He movido todas las imágenes a la carpeta `img/` y he actualizado correctamente sus rutas en el HTML.

### Validación
He pasado todas las páginas principales por el validador oficial de la W3C (validator.w3.org) y no presentan errores ni advertencias. Las capturas de estas validaciones se encuentran guardadas en mi carpeta de evidencias.

### Checklist de Evidencias
-La carpeta `docs/memoria-proyecto.md` con las respuestas del cuestionario (bloques A–H) y la ficha técnica.
-Mapa del sitio, boceto del menú y wireframes (guardados en `evidencias/`).
-Tabla de funcionalidades con criterios de aceptación (Bloque E de la memoria).
-Carpeta `evidencias/ia/` con capturas, registro de prompts y fichas de las actividades.
-Tabla accesible, ficha detallada, metadatos y recurso multimedia (en los archivos HTML).
-Revisión de accesibilidad (capturas del validador W3C) e informe de errores corregidos (`docs/informe-errores.md`).



---

## Reflexión final y preguntas para la tutoría

**1. ¿Qué parte de mi proyecto está menos clara o peor estructurada?**
Al principio, la organización de las carpetas fue lo que más me costó. Tenía todos los archivos HTML e imágenes mezclados en la raíz. Sin embargo, en esta entrega ya lo he solucionado creando la carpeta `img/` para las imágenes, `docs/` para la documentación y `evidencias/` para las pruebas. Creo que ahora la estructura es mucho más limpia y profesional.

**2. ¿Qué decisión técnica necesito validar con el profesor?**
Me gustaría confirmar contigo si es correcto usar `<meta name="og:title">` en lugar de `<meta property="og:title">` para los metadatos de Open Graph. En clase no especificamos este detalle y he visto que en internet se usan ambas formas, así que quiero asegurarme de cuál es la más adecuada para la entrega.

**3. ¿Qué me ha enseñado la IA que no sabía y qué me ha respondido mal?**
La IA me ha enseñado conceptos clave, como que el menú de navegación `<nav>` nunca debe ir dentro de `<main>`. En cuanto a los errores, recuerdo que le pregunté si usar el atributo `border="1"` en una tabla era una buena práctica, y acertó al decirme que no. Pero en otra consulta, me sugirió una estructura de tabla sin la etiqueta `<caption>`, lo cual es un fallo de accesibilidad. Lo detecté y lo corregí consultando la documentación de la MDN.

**4. ¿Qué cambiaría si el número de usuarios o datos creciera considerablemente?**
Si mi catálogo de libros creciera mucho, tendría que cambiar los archivos HTML estáticos por una base de datos real y añadir sentencias sql. Además, necesitaría implementar un sistema de búsqueda y filtros mucho más potente en el servidor, y añadir paginación en la página del catálogo para no mostrar todos los libros de golpe y saturar al usuario.


## 🌐 Web publicada
Puedes visitar el proyecto en vivo en GitHub Pages aquí: [Booker en GitHub Pages](https://jennigr4.github.io/booker-lmsgi/)










