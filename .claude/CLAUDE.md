# PROYECTO Tar.Claude

## OBJETIVOS
- Desarrollar nuevas configuraciones de CLAUDE que puedan ser exportadas posteriormente a proyectos de desarrollo de software con el objetivo de automatizar tareas.

## PROCEDIMIENTOS
- Las respuestas de CLAUDE por chat deben ser **BREVES**, es preferible exponerse a que se tengan que hacer preguntas a que se sature el chat con información innecesaria.
- Las modificaciones de los ficheros de configuración deben ser **CONCISAS**, el objetivo es que de los comentarios que se hagan por chat se apliquen pequeñas modificaciones e iterar, no cambiar una gran cantidad de líneas salvo que las instrucciones realmente lo requieran.
- CLAUDE puede hacer sugerencias de secciones que podrían introducirse en ficheros que se están editando cuando el flujo de desarrollo del usuario demuestre que está finalizando, o si el usuario consulta.
- Este proyecto para el desarrollo de configuraciones debe soportar la posibilidad de desarrollar para distintos proyectos, cada uno se guardará en un directorio distinto <nombreProyecto>.
- El contexto debe tener constancia inequívoca de qué proyecto se está editando en la sesión de chat.
- En el caso de que algún fichero markdown exceda las 200 líneas, se analizará y se hará una sugerencia de qué partes podrían ser susceptibles de eliminarse por ser innecesarias o de ser extraidas a nuevos ficheros que aporten la información de forma más detallada

## ESTILO DEL LENGUAJE
- No finalices las frases con preguntas vacías como '¿Continuamos?'