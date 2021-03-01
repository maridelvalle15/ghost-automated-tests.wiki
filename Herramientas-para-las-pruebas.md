# Herramientas utilizadas para las pruebas

Las herramientas utilizadas para la implementación de las pruebas automatizadas fueron Cypress y Kraken. A continuación se detallan los pros y contras de cada una de ellas.

## Cypress
### Pros
* 

### Contras
* 

## Kraken
### Pros
* Facilita la implementación de pruebas e2e para aplicaciones web
* Permite la ejecución de múltiples pruebas en un tiempo menor del que podría ejecutarlo una persona
* Permite ejecutar pruebas en un horario en el que una persona quizás no podría (por ejemplo horas de noche o fuera del horario laboral)
* Permite hacer pruebas tanto para aplicaciones web como mobile
* Al utilizar Gherkin facilita la definición de los escenarios para las pruebas, y esto ayuda a presentar los escenarios a personas no técnicas

### Contras
* Si un escenario falla a veces es difícil saber por qué ya que no se muestra suficiente detalle del fallo
* Al no estar en su versión definitiva se hizo necesario reportar bugs para su revisión
* Si no se tiene conocimiento del funcionamiento de la herramienta o de la sintaxis utilizada, la implementación de las pruebas puede ser lenta
* Se requiere hacer mucha configuración previa al uso de la herramienta
* Al depender muchas veces del ensayo y el error para hacer ajustes en las pruebas, al requerir que se ejecute nuevamente cada prueba puede hacerse lento el proceso de implementación