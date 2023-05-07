# Pruebas de extremo a extremo con Cypress y Kraken.

A continuación se relaciona los pros y contras de las herramientas usadas en las pruebas de extremo a extremo al CMS Ghost en su versión 3.41.1.

## Cypress
### Pros
* El api de cypress es facil de usar y se puede aprovechar el potencial de node.js
* Es posible hacer uso de fakes.js para el ingreso de datos a las pruebas
* Puede ser ejecutado en modo headless
* Genera videos de la ejecución de cada escenario de prueba
* Tanto en el video como en la ejecución en browser las pruebas muestran el paso a paso de la ejecución
* Cuando se utiliza a través del browser es posible visualizar que ocurrió en cada paso de la prueba
* Es posible volver a ejecutar la prueba fácilmente con un click en la opción de recarga

### Contras
* Como toda herramienta requiere una curva de aprendizaje y por lo tanto al principio se dificulta llegar a los elementos del dom de la página que se está probando.
* Cuando se ejecuta en modo headless al generar los videos de la prueba, la ejecución es más lenta.