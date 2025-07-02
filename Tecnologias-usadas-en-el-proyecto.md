- *Backend*: Para el backend del sistema, se uso [node.js](https://nodejs.org/en) y [express](https://expressjs.com), tecnologías de javascript y Java utilizadas para el desarrollo del sistema web, express se utilizó especialmente en la creación de las APIs, para comunicar el sistema y la base de datos que guardaba la información de los trabajadores, robots e incidencias. Las pruebas a realizar son principalmente pruebas de APIs, pues son las principales interacciones que se realizan al utilizar el sistema, además, también se puede considerar pruebas para requisitos no funcionales, como la rapidez de respuesta de las APIs y la cantidad de solicitudes HTTP que puede recibir el sistema.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/Stack/pern.png" alt="pern" width="400" height="200">

- *Base de Datos*: La base de datos utilizada para el sistema es [postgreSQL](https://www.postgresql.org/), una base de datos relacional, útil para relacionar las incidencias con los trabajadores y robots. Se pueden realizar pruebas de disponibilidad o de integridad de datos, aunque las pruebas de las APIs también indican que la base de datos está entregando correctamente la información.

- *Nube*: Se asignó a la pipeline del proyecto, una pipeline de [Azure](https://azure.microsoft.com/es-es/), un servicio de información en la nube de Microsoft. Se pueden realizar pruebas de la disponibilidad de este servicio de nube en el sistema.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/Stack/azure.png" alt="azure" width="300" height="200">

- *Frontend*: Para el frontend del sistema, se utilizo [React](https://es.react.dev/), un Framework útil para crear la interfaz del sistema web, utilizado para manejar las rutas de la interfaz del sistema, la creación y edición de las incidencias, el filtro y búsqueda de estas. Las pruebas a realizar es que funcionen correctamente las rutas del sistema web, que las interacciones del usuario sean correctas y que los formularios entreguen correctamente los datos al Backend.

- *Testing*: Para realizar las pruebas del sistema, se utiliza [Mocha](https://mochajs.org/)/[Chai](https://www.chaijs.com/), una herramienta de pruebas de Javascript, en especial útil para probar Node.js. Estas herramientas son muy útiles para crear suites de pruebas y probar el código mientras se ejecuta.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/Stack/testing.png" alt="testing" width="400" height="150">

- *CI/CD*: [Jenkins](https://www.jenkins.io/) es una herramienta de automatización de tareas relacionadas a la construcción, testing y despliegue de Software. Esta herramienta se encarga de apoyar el proceso de CI/CD en el desarrollo de Software, apoyando a la eficiencia en los equipos de desarrollo de Software. Integrado con Github y lo relacionado a Testing para automatizar las pruebas en algunas ramas.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/Stack/jenkins.jpg" alt="jenkins" width="400" height="200">

- *Selenium*: [Herramienta de automatización](https://www.selenium.dev/) utilizada para realizar testing en páginas web, apoyando a la eficiencia de las pruebas de Frontend y del funcionamiento de aplicaciones web, muestra cada acción realizada en la página (rellenado de texto, selección de botones, peticiones HTTP) y ejecuta las pruebas, mostrando si los resultados esperados fueron obtenidos correctamente. Fue utilizado para automatizar las pruebas ya creadas con mocha/chai.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/Stack/selenium.png" alt="selenium" width="150" height="100">

- *Github*: Herramienta utilizada para guardar en repositorios el código creado y la correspondiente documentación. Se integró con Jenkins, la cual verifica el correcto funcionamiento de algunas ramas, como *main*, *develop* y algunas ramas *feature*

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/Stack/github.png" alt="github" width="300" height="100">

- *Comunicación*: Para la comunicación interna del equipo, se utilizo [Discord](https://discord.com/) y [Whatsapp](https://www.whatsapp.com/). Para la organización del avance del progreso y la organización de las tareas, se uso [Jira](https://www.atlassian.com/es/software/jira), especialmente el apartado de Kanban. Una herramienta que integraba la comunicación con respecto a las otras herramientas es [Slack](https://slack.com/intl/es-cl/), se integró que se recibieran mensajes de pushes en Github, pruebas realizadas en Jenkins y actualizaciones del tablero en Jira.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/Stack/discord.png" alt="discord" width="100" height="100">
<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/Stack/jira.png" alt="jira" width="300" height="100">
<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/Stack/slack.png" alt="slack" width="200" height="100">

