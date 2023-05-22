# Funcionalidades de las pruebas VRT
|Id|Funcionalidad|Descripción|
|--|--|--|
|FN001|Inicio de sesión|Permite el acceso a ghost|
|FN002|Páginas|Permite ver las páginas creadas agregar o editarlas|
|FN003|Posts|Muestra los posts creados en el cms y permite crear nuevos post o editarlos.|
|FN004|Tags|Permite ver los tags previamente creados y adicionalmente es posible crearlos o editarlos.|
|FN005|Staff|Permite visualizar usuarios creados en el entorno con diferesntes roles.|
|FN006|Code injection|Permite inyectar codigo en la parte superior o inferior de las páginas.|
|FN007|Publicar post programado|Permite crear un post y programar su publicación.|
|FN008|Settings page|Permite configurar el cms respecto de la información de una publicación.|
|FN009|Diseñar página|Permite editar el diseño de la página respecto de navegación y temas.|
|FN010|Publicación de post|Permite publicar post que previamente están en borrador.|
|FN011|Edición de Post|Permite editar un Post que previamente fue creado.|
|FN012|Edición de Tag|Permite editar Tag que previamente fue creado.|
|FN013|Edición de Página|Permite editar una Página que previamente fue creada.|
|FN014|Habilitar opción de Miembros|Permite habilitar la opción Members en el módulo Labs.|
|FN015|Agregar nuevo miembro|Permite agregar nuevos miembros en la herramienta.|
|FN016|Actualizar  perfil|Permite actualizar los campos del perfil|
|FN017|Regeneracion de token|Permite que se pueda regenerar el token del CMS|
|FN018|View about|Permite vizualizar el contenido modulo About|
|FN019|View resources|Permite vizualizar el contenido del modulo Resources|
|FN020|Reset Password|Permite restablecer la contrasena de usuario|


# 40 Escenarios con la toma de screenshots
Escenarios

# 10 Escenarios modificados para ejecución en la nueva versión de ghost (4.44.0)
Escenarios

# Código para la generación del reporte HTML de comparación de imágenes de la ejecución de pruebas
enlace al código

# 5 diferencias visuales
diferencias visuales

# Evaluación de pros y contras de resemble js y backstop js.

## Resemble JS
### Pros
* Permite la comparación de imágenes sin la especificidad de un test creado
* Existe documentación en internet acerca de sus características 
* Facilidad de integración al ser basada en javascript
* Es una herramienta Free y Open Source.
* Es una herramienta más simple y fácil de usar que BackstopJS, y puede ser útil para pruebas de regresión visuales de menor escala.
* Es una herramienta de código abierto y gratuita.
* Permite la integración con otras herramientas de automatización y herramientas de CI/CD.

### Contras
* Solo funciona con chrome
* Dificultad al comparar imágenes de distintos tamaños
* Tarda la comparación de imágenes con esta herramienta
* Teniendo en cuenta estas premisas, obliga a realizar una análisis y revisión de los resultados arrojados
* No es tan escalable como BackstopJS y puede no ser adecuada para sitios web de gran escala.
* No cuenta con una comunidad tan activa como BackstopJS.
* Puede ser menos precisa en algunos casos que BackstopJS.


## Backstop JS
### Pros
* Generación detallada de informes
* Al igual que Resemble JS, BackstopJS es una herramienta Open Source para pruebas en aplicaciones web
* Permite la extracción de información visual de interfaces y realizar comparaciones visuales
* Su instalación es sencilla, solo basta con la ejecución de un comando y ya contamos con Backstrop en el proyecto
* Permite realizar pruebas de regresión visual para sitios web de gran escala.
* Permite la integración con otras herramientas de automatización como CI/CD, lo que facilita la implementación de las pruebas de regresión en el proceso de entrega continua.
* Cuenta con una comunidad activa y soporte de la empresa que la desarrolla.

### Contras
* Se dificulta la curva de aprendizaje sobre la herramienta
* Depende de la especificidad de una prueba para su ejecución
* Puede tener una curva de aprendizaje un poco alta, especialmente si no tienes experiencia previa con herramientas similares.
* La configuración puede ser compleja y puede llevar algún tiempo obtener los resultados deseados.
* Requiere una infraestructura adecuada para su ejecución, como un entorno de pruebas aislado.


# Video de explicación del procedimiento realizado
Enlace al video