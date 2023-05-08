# Evaluación de pros y contras de Cypress y Kraken

A continuación se relaciona los pros y contras de las herramientas usadas en las pruebas de extremo a extremo al CMS Ghost en su versión 3.41.1.

## Cypress
### Pros
* El api de cypress es facil de usar y se puede aprovechar el potencial de node.js
* Es posible hacer uso de faker.js para el ingreso de datos a las pruebas
* Puede ser ejecutado en modo headless
* Genera videos de la ejecución de cada escenario de prueba
* Tanto en el video como en la ejecución en browser las pruebas muestran el paso a paso de la ejecución
* Cuando se utiliza a través del browser es posible visualizar que ocurrió en cada paso de la prueba
* Es posible volver a ejecutar la prueba fácilmente con un click en la opción de recarga
* La curva de aprendizaje de Cypress es sencilla, basta con configurar los primeros escenarios para familiarizarse y continuar trabajando
* Al ejecutarse en headless puede utilizarse en integración continua
* Kraken puede ser usado multiplataforma
* El hecho de que kraken use gherkin y el método Given When Then esto hace que pueda ser llevado facilmente a otros lenguajes de programación para llevarlo a otras apis de pruebas.
*

### Contras
* Como toda herramienta requiere una curva de aprendizaje y por lo tanto al principio se dificulta llegar a los elementos del dom de la página que se está probando.
* Cuando se ejecuta en modo headless al generar los videos de la prueba, la ejecución es más lenta.
* Cuando se presentan errores de tipo funcional, por ejemplo, un campo con límite de caracteres la herramienta genera un error que no tiene nada que ver y esto ocasiona perdida de tiempo en la depuración, aunque también ayudó a identificar un error en Ghost
* Puede entrar en conflictos con la aplicación de prueba ya que por ejemplo si se tiene iniciada la sesión en la aplicación y se inicia se sesión con cypress puede entrar en conflictos
* Kraken se puede volver complicado en su curva de aprendizaje
* Kraken y Cypress tienen muchos problemas de compatibilidad con versiones de node se tuvieron que hacer muchas pruebas con distintas versiones para llegar a la correcta y en algunos casos se uso la 14 que para Nodejs es la mínima LTS.


## Kraken
### Pros
* La cantidad de código necesario para la creación de un escenario es poco en relación a cypress
* Al tener el patrón Given When Then en su esencia es muy natural escribir el escenario y es muy interesante la forma en la que se asocia lo escrito en gherkin con código javascript para la ejecución de la prueba.
* Es bastante rápido
### Contras
* Documentación escasa
* Dificultad para entender la primera vez la herramienta precisamente va atado al punto anterior.
* Dificultades para poner a funcionar el ambiente 
* El scaffold no crea un package.json automáticamente y es necesario para instalar los paquetes de node, dicha tarea debe hacerse manual.