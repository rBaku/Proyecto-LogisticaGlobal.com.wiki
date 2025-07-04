El codigo se subio a Github para coordinar el avance colaborativo del código, como se ve en la imagen.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/github.PNG" alt="github" width="500" height="250">

Se manejan las ramas en base a Gitflow, con ramas main, develop y features.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/branches.PNG" alt="ramas github" width="250" height="250">

Ejemplos del código para la entrega 1 de la asignatura de Pruebas de Software, backend y frontend.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/server.PNG" alt="backend" width="600" height="300">

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/app.PNG" alt="frontend" width="600" height="300">

Se integró junto a github distintas herramientas para el apoyo del equipo y la coordinación en el desarrollo del proyecto, como se muestra a continuación:

1. **Slack**: Se integro un bot que avisa de la creación de ramas, cuando se realiza un push o pull en Github. Además también se integró con Jira, como se ve en las siguientes imagenes.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/slack-github.PNG" alt="slack-github" width="550" height="300">

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/slack-jira.PNG" alt="slack-jira" width="550" height="300">

2. **Jira**: Se crea un equipo de Jira para manejar las tareas a realizar durante el proyecto, para coordinar el equipo y realizar avances. Como se ve en las imágenes, se utiliza Kanban para gestionar las tareas y se priorizan según la urgencia para el proyecto.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/kanban.PNG" alt="Kanban" width="550" height="300">

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/tablero.PNG" alt="Tablero de priorizacion" width="550" height="300">

El tablero con las tareas realizadas para la entrega 3 se encuentra en el siguiente [link](https://proyecto-inf331-grupo8.atlassian.net/jira/software/projects/KAN/boards/1). Es importante considerar que el campo de "Puntos de Historia" se puede observar dentro de la descripción de cada tarea, un Punto de Historia equivale a unas 6 horas de trabajo para desarrollar completamente la tarea.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/tablero3.PNG" alt="Tablero entrega 3" width="500" height="400">

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/tarea.PNG" alt="Tarea y PH" width="550" height="250">

3. **Correo electrónico**: Para tener otro canal de información sobre los avances realizados por el equipo en Github, se configuró que los push realizados envíen un correo, lo que permite inmediatamente acceder al repositorio.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/correo.PNG" alt="Correo" width="500" height="200">

4. **Jenkins**: Una herramienta de CI/CD utilizada para compilar y testear proyectos de Software, facilitando el versionamiento de un proyecto. [Jenkins](https://www.jenkins.io/) automatiza y apoya el despliegue de los proyectos en base a pipelines y pluggins. Se instalo Jenkins en la nube y se integro a Slack y Github para apoyar el desarrollo del equipo. En la siguiente imagen se puede observar un bot de Jenkins en Slack que informa cuando testea los pushs recientes en el repositorio. Utiliza un *jenkins.file*

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/jenkins.PNG" alt="jenkins" width="300" height="150">

### Actualización de evidencia de la branch principal y builds recientes:

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/evidenciaAuto/jenkinsbranch.PNG" alt="jenkinsbranch" width="500" height="300">

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/evidenciaAuto/jenkinsbuild1.PNG" alt="jenkinsbuild1" width="500" height="250">

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/evidenciaAuto/jenkinsbuild2.PNG" alt="jenkinsbuild2" width="400" height="200">

5. **Selenium**: Una herramienta de automatización de pruebas de aplicaciones web, automatizando las pruebas en el frontend de la aplicación, realizando ajustes del navegador, seleccionando botones, rellenando formularios y revisando si el resultado esperado es idéntico al resultado obtenido. Se utilizo *Selenium IDE* para una mejor visualización del proceso y una mayor facilidad para utilizar la herramienta.

A continuación se muestra una imagen de la herramienta, algunas pruebas y detalles como comandos y objetivos de los tests:

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/evidenciaAuto/seleniumtest.png" alt="seleniumtest" width="400" height="500">