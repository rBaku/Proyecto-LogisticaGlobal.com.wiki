El codigo se subio a Github para coordinar el avance colaborativo del código, como se ve en la imagen.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/github.PNG" alt="github" width="750" height="350">

Se manejan las ramas en base a Gitflow, con ramas main, develop y features.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/branches.PNG" alt="ramas github" width="400" height="300">

Ejemplos del código para la entrega 1 de la asignatura de Pruebas de Software, backend y frontend.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/server.PNG" alt="backend" width="750" height="350">

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/app.PNG" alt="frontend" width="750" height="350">

Se integró junto a github distintas herramientas para el apoyo del equipo y la coordinación en el desarrollo del proyecto, como se muestra a continuación:

1. **Slack**: Se integro un bot que avisa de la creación de ramas, cuando se realiza un push o pull en Github. Además también se integró con Jira, como se ve en las siguientes imagenes.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/slack-github.PNG" alt="slack-github" width="750" height="350">

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/slack-jira.PNG" alt="slack-jira" width="750" height="350">

2. **Jira**: Se crea un equipo de Jira para manejar las tareas a realizar durante el proyecto, para coordinar el equipo y realizar avances. Como se ve en las imágenes, se utiliza Kanban para gestionar las tareas y se priorizan según la urgencia para el proyecto.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/kanban.PNG" alt="Kanban" width="750" height="350">

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/tablero.PNG" alt="Tablero de priorizacion" width="750" height="350">

3. **Correo electrónico**: Para tener otro canal de información sobre los avances realizados por el equipo en Github, se configuró que los push realizados envíen un correo, lo que permite inmediatamente acceder al repositorio.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/correo.PNG" alt="Correo" width="750" height="350">

4. **Jenkins**: Una herramienta de CI/CD utilizada para compilar y testear proyectos de Software, facilitando el versionamiento de un proyecto. [Jenkins](https://www.jenkins.io/) automatiza y apoya el despliegue de los proyectos en base a pipelines y pluggins. Se instalo Jenkins en la nube y se integro a Slack y Github para apoyar el desarrollo del equipo. En la siguiente imagen se puede observar un bot de la pipeline de Jenkins en Slack que informa cuando testea los pushs recientes en el repositorio.

<img src="https://github.com/rBaku/Proyecto-LogisticaGlobal.com/blob/main/imagenes/jenkins.PNG" alt="Correo" width="450" height="350">