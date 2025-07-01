# Manejo de robots

En la empresa se utilizan actualmente una gran variedad de robots para manejar el almacén, cada robot es individualizado con un ID para llevar un registro de su situación actual y la información de estos. El sistema permite acceder a una lista de los robots para observar el estado actual, esto está conectado al manejo de las incidencias, pues los IDs de los robots guardados en sistema, están disponibles al crear una incidencia. Actualmente, el sistema permite las siguientes funcionalidades.

## Lista de robots

Al ingresar a la página, se mostrará una lista de los robots guardados actualmente del sistema, cada uno tiene una ID distinta y se muestra información como el ID, nombre, el estado y los incidentes relacionados al robot que están pendientes. A partir de esta página, se puede ingresar un nuevo robot al sistema y eliminar un robot.

## Ingreso de un nuevo robot

Al intentar ingresar un nuevo robot al sistema, se abrirá un modal donde se solicita toda la información relacionada a los robots.

- **id**: Id asociado al robot de la empresa, es único para cada uno y será utilizado al crear incidencias, pues puede ser seleccionado entre una lista de los robots guardados.

- **name**: Nombre del robot de la empresa, también se agrega información sobre su área de trabajo.

- **state**: Estado operacional actual del robot, puede ser "Operativo", "Fuera de servicio" o "En reparación".

## Eliminación de un robot guardado

El sistema permite eliminar el registro de un robot en el sistema, esto se puede realizar en los botones junto con cada robot mostrado en la lista, puede ser útil en caso de que la empresa deseche un robot o que ya no este operativo definitivamente. Se debe manejar con cuidado, debido a que eliminar el registro del robot es permanente, por lo que solo lo puede realizar un usuario tipo **admin**

## Actualización de estado de un robot

Es importante actualizar el estado de cada robot, pues permite mantener un registro de la situación actual de la empresa y sus robots, esta actualización es realizada por los técnicos cuando se realiza la revisión técnica de una incidencia, aunque también lo pueden realizar usuarios **admin**