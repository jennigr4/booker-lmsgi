Datos que voy a tabular: Catálogo de libros de Booker con sus páginas y años.

Encabezados de fila: El título del libro (identifica la fila).

Encabezados de columna: Autor, Género, Páginas, Año.

¿Hay totales? Sí, una fila al final con la suma de páginas y el total de libros.

Decisión técnica: Usaré <th scope="row"> en la primera columna para que el lector de pantalla asocie los datos a ese libro. Usaré <tfoot> para los totales.

Decisiones sobre encabezados:
He decidido usar scope="row" en la primera columna (Género Literario) porque cada género identifica los datos de su fila. Sin este atributo, un lector de pantalla no sabría a qué género corresponden los números. Los valores numéricos usan la etiqueta <td> porque son datos.

Uso de IA:
Pregunté a la IA: "Estructura HTML5 para tabla de ventas con encabezados de fila y columna". La IA sugirió usar scope="row" y scope="col". Lo acepté y lo probé en W3C HTML Validator para asegurar que era correcto.