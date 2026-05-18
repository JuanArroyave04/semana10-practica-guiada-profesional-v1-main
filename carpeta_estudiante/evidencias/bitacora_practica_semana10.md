# Bitacora de practica - Semana 10

## Juan Esteban Rendon Arroyave

## Objetivo del sistema evaluado

El objetivo funcional de la aplicación es validar registros de producción rural, revisar si los datos ingresados son correctos y mostrar una salida clara para el usuario.  
El sistema debe identificar errores, advertencias o registros exitosos según la información ingresada, como producto, cantidad, unidad, responsable y fecha.

## Registro de acciones

| Nº | Accion realizada | Dato ingresado | Resultado esperado | Resultado obtenido | Interpretacion |
|---|---|---|---|---|---|
| 1 | Abrir el proyecto en VS Code | No aplica | Ver archivos organizados | Se observaron carpetas y archivos organizados: `index.html`, `css/styles.css`, `js/app.js`, `data` y `evidencias`. | El proyecto tiene una estructura clara y permite ubicar fácilmente los archivos principales. |
| 2 | Ejecutar index.html | No aplica | Pagina cargada correctamente | La página cargó correctamente en el navegador y mostró el formulario de registro rural. | La interfaz principal funciona y permite iniciar las pruebas manuales. |
| 3 | Revisar consola | No aplica | Sin errores en rojo | No se observaron errores críticos en rojo al cargar la página. | El proyecto no presenta fallos graves de carga o sintaxis al iniciar. |
| 4 | Probar dato valido | Leche, 12 litros | Mensaje de exito | El sistema mostró un mensaje de éxito indicando que el registro fue procesado. | La aplicación acepta datos válidos, aunque el mensaje podía ser más específico. |
| 5 | Probar campo vacio | Producto vacio | Error por campo obligatorio | El sistema mostró un mensaje de error por falta de información en el registro. | La validación detecta campos vacíos, pero el mensaje debe indicar con mayor claridad que todos los campos son obligatorios. |
| 6 | Probar texto en cantidad | abc | Error por dato no numerico | El sistema podía procesar el registro como si fuera válido. | Esta salida necesitaba mejora, porque `abc` no es una cantidad numérica válida. |
| 7 | Probar cantidad negativa | -5 | Error por cantidad negativa | El sistema mostró un error indicando que la cantidad no puede ser negativa. | La validación funciona correctamente para cantidades menores que cero. |
| 8 | Probar cantidad cero | 0 | Advertencia | El sistema podía mostrar éxito en vez de advertencia. | Esta salida necesitaba mejora, porque una cantidad en cero debe revisarse antes de aceptar el registro. |
| 9 | Probar cantidad muy alta | 99999 | Advertencia | El sistema mostró una advertencia indicando que el dato era alto y debía revisarse. | La aplicación detecta valores inusuales, aunque el mensaje podía ser más claro. |
| 10 | Repetir pruebas despues de mejorar | Varios casos | Mayor numero de casos cumplidos | Después de ajustar la lógica de validación, los casos de error, advertencia y éxito se interpretan mejor. | La mejora permitió que el sistema se acercara más al objetivo funcional de validar correctamente las salidas. |

## Mensajes interpretados

1. Mensaje observado:  
   **Falta informacion en el registro.**

   - Interpretacion:  
   Este mensaje significa que uno o varios campos obligatorios quedaron vacíos. El sistema no debería continuar hasta que el usuario complete todos los datos requeridos.

2. Mensaje observado:  
   **La cantidad no puede ser negativa.**

   - Interpretacion:  
   Este mensaje significa que el usuario ingresó un valor inválido, porque una producción rural no puede registrarse con cantidades menores que cero.

## Validacion del objetivo

- ¿El sistema cumple su objetivo funcional? ¿Por que?

El sistema cumple parcialmente su objetivo funcional, porque permite ingresar registros rurales, mostrar salidas y detectar algunos errores importantes, como campos vacíos o cantidades negativas.  
Sin embargo, en la versión inicial no cumple completamente, porque todavía necesita mejorar la validación de cantidades no numéricas, cantidades en cero y producción baja.

- ¿Que salida fue mas clara?

La salida más clara fue:  
**La cantidad no puede ser negativa.**

Fue clara porque explica directamente cuál es el problema y por qué el dato no debe aceptarse.

- ¿Que salida necesitaba mejora?

La salida que más necesitaba mejora fue cuando se ingresó texto en cantidad, por ejemplo:  
**abc**

El sistema debía mostrar un error por dato no numérico, pero podía procesar el registro como si fuera correcto. Esa validación debía corregirse usando una revisión numérica antes de aceptar el dato.

## Conclusion breve

En esta práctica aprendí que no basta con que una página cargue correctamente, también es necesario observar las salidas que muestra al usuario.  
Al probar diferentes datos, pude identificar cuándo el sistema mostraba mensajes correctos y cuándo necesitaba mejorar.  
La comparación entre resultado esperado y resultado obtenido ayuda a detectar errores lógicos en la aplicación.  
También entendí la importancia de validar campos vacíos, cantidades negativas, valores no numéricos y datos inusuales.  
La consola del navegador y las pruebas manuales son herramientas útiles para revisar el comportamiento del sistema.  
Interpretar mensajes de error, advertencia y éxito permite mejorar la calidad de una página web.  
Después de revisar los resultados, el sistema puede ajustarse para cumplir mejor su objetivo funcional.