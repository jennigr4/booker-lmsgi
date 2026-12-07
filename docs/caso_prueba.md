\# Casos de prueba: Formulario de Registro de Booker



\## 1. Tabla de requisitos y atributos HTML



| Requisito | Atributo HTML5 utilizado | Validación cliente (navegador) | Validación servidor (conceptual) | Caso de prueba asociado |

| :--- | :--- | :--- | :--- | :--- |

| \*\*Nombre y apellidos obligatorios\*\* | `type="text" required` | El navegador rechaza si el campo está vacío. | `NOT NULL` en la base de datos. | Caso 1 |

| \*\*Email obligatorio y con formato\*\* | `type="email" required` | Rechaza si está vacío o no tiene formato de email (falta la @). | `NOT NULL` + Validación con expresión regular (Regex). | Caso 2 |

| \*\*Teléfono formato español\*\* | `type="tel" required pattern="^\\+34 \[0-9]{3} \[0-9]{3} \[0-9]{3}$"` | Rechaza si no cumple el patrón exacto (ej. si tiene letras o faltan espacios). | Validación con expresión regular (Regex) en el backend. | Caso 3 |

| \*\*Fecha no futura\*\* | `type="date" required max="2008-11-22"` | Rechaza fechas posteriores al 22/11/2008 (el atributo `max`). | Comparación de fechas en el servidor. | Caso 4 |

| \*\*Contraseña mínimo 8 caracteres\*\* | `type="password" required minlength="8"` | Rechaza si tiene menos de 8 caracteres. | Comprobación de longitud en el servidor. | Caso 5 |




\---



\## 2. Ejecución de casos de prueba



Aquí documento las pruebas realizadas en el navegador, comprobando que el formulario se comporta como se espera.



| # | Tipo | Nombre | Email | Teléfono | Fecha Nac. | Contraseña | Resultado Esperado | Resultado Obtenido |

| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

| \*\*1\*\* | Válido | Laura | `laura@booker.com` | `+34 666 777 888` | `1995-05-10` | `Password123` | ✅ Acepta y permite enviar. | ✅ (Captura `caso1\_valido.png`) |

| \*\*2\*\* | Inválido | (Vacío) | `laura@booker.com` | `+34 666 777 888` | `1995-05-10` | `Password123` | ❌ Rechaza. El navegador muestra "Rellena este campo". | ❌ (Captura `caso2\_nombre\_vacio.png`) |

| \*\*3\*\* | Inválido | Laura | `laura@booker.com` | `abc123` | `1995-05-10` | `Password123` | ❌ Rechaza. Muestra error de formato de teléfono. | ❌ (Captura `caso3\_tel\_error.png`) |

| \*\*4\*\* | Inválido | Laura | `laura@booker.com` | `+34 666 777 888` | `2026-12-01` | `Password123` | ❌ Rechaza. Muestra error de fecha (supera el `max`). | ❌ (Captura `caso4\_fecha\_futura.png`) |

| \*\*5\*\* | Inválido | Laura | `laura@booker.com` | `+34 666 777 888` | `1995-05-10` | `123` | ❌ Rechaza. Error de longitud mínima en la contraseña. | ❌ (Captura `caso5\_pass\_corta.png`) |




\---

\*\*Nota sobre la validación de servidor:\*\* Como el proyecto Booker es actualmente un sitio estático sin backend (PHP/Node.js), la validación de servidor queda documentada a nivel teórico. En un entorno real, el servidor recibiría los datos del `method="post"` y volvería a comprobar las reglas (que el email no exista ya, que el teléfono cumpla el patrón, etc.) antes de guardar nada en la base de datos.
\*\*También me  ha dado algún que otro error y lo he incluido en las capturas de evidencias antes de corregirlo

