

Reflexión crítica sobre el uso de IA

¿Qué parte hiciste tú? La estructura HTML completa y la decisión de usar scope="row" en la primera columna y scope="col" en los meses, además de separar los totales en <tfoot>.

¿Qué sugirió la IA? La IA me sugirió usar los atributos scope y estructurar la tabla con secciones. Acepté la sugerencia y la validé. También me sugirió añadir id y headers a cada celda, pero lo rechacé porque para esta tabla simple scope es suficiente y el código queda más limpio.

¿Qué prueba lo demuestra? La validación en el W3C HTML Validator sin errores y el caso de prueba de navegación (el lector de pantalla anuncia correctamente "Realismo mágico, Febrero, 1050").

¿Qué cambiaría? Si la tabla tuviera muchos años, usaría <colgroup> para agrupar visualmente las columnas.

