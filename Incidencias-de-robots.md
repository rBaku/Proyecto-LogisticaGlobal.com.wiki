# Manejo de incidencias

Una de las funcionalidades principales del sistema, si no es que la funcionalidad principal, es el manejo de incidencias de robots, esto basado en el proceso actual que sigue la empresa, manteniendo la creación y edición de incidencias de manera similar por cada empleado. El sistema maneja la creación de una o más incidencias, las distintas formas de edición de una incidencia dependiendo del estado actual de esta, la eliminación de una incidencia y una lista de incidencias o filtrado según cada uno de los atributos de una incidencia, como el estado actual de la incidencia o el ID.

## Creación de una incidencia

A partir del registro físico de un incidente, al acceder a la página de creación de incidencias, se pueden ingresar los datos de la incidencia en distintos campos, estos son los siguientes:

- **company_report_id**: El ID asignado por la empresa a la incidencia, es un campo obligatorio a llenar, pues permite seguir el accidente registrado. Puede haber más de una incidencia con este mismo ID, pues al crear una incidencia, se guarda una por cada robot involucrado.

- **robot_id**: El ID asignado a cada robot de la empresa, al querer asignar un robot a la incidencia, se despliega una lista de id de los robots que están actualmente guardados en el sistema, al seleccionar se guarda el id en la incidencia. Se puede asignar más de un ID a la incidencia, lo que creará una incidencia del sistema por cada robot.

- **incident_timestamp**: La fecha y hora en que ocurrió la incidencia y que se guardará en el sistema.

- **location**: Ubicación en donde ocurrió el accidente de uno o más robots.

- **type**: El tipo de accidentes que ocurren entre los robots, se puede elegir entre *fallo mecánico*, *Colisión*, *Error de software*, *Batería baja*, *Obstrucción* y *Otro*.

- **cause**: La causa del incidente, se puede agregar una explicación en la incidencia del origen, si es que se ha determinado, del accidente.

- **assigned_technician_id**: El ID de los técnicos asignados, cuando se quiere asignar a un técnico a la incidencias, se despliega una lista de los técnicos que se han guardado en el sistema, se puede asginar más de un técnico a la incidencia.

Hay otros campos relacionados a la incidencia, pero que no son definidos al crearla; en el caso del status, el sistema asigna automáticamente el estado de "Creado", mientras que hay campos que no pueden ser editados inicialmente, pues van a ser editados posteriormente en el proceso, como el comentario del técnico, el estado inicial de los robots o la gravedad.

## Lista de incidencias

Desde la página inicial del sistema, también se puede acceder a la lista de las incidencias guardadas actualmente en el sistema, mostrando parte de la información de estas. A partir de esta vista, se puede acceder a los detalles de esta, editarlas o eliminarlas, además, también se pueden filtrar según distintos campos que se manejan en la incidencia, como la gravedad del incidente o la fecha.

## Detalles de una incidencia

A partir de la lista de incidencias, se puede acceder a la información de cada incidencia mostrada, lo que abrirá un modal que despliega toda la información asociada a la incidencia actual.

## Edición de una incidencia

En distintas etapas del proceso que siguen las incidencias de la empresa, se requiere editar las incidencias, aunque solo unos pocos campos. Cada empleado de la empresa puede acceder a las incidencias, pero según el estado actual de estas, un supervisor o un técnico tiene la capacidad de actualizar su información y cambiar el estado actual de la incidencia. Actualmente, el sistema permite que un supevisor edite las incidencias cuando han sido creadas, para asignar los técnicos y calificar la gravedad actual del accidente, en una escala de 1 a 10. Además, permite que los técnicos, posterior a revisar los robots involucrados, cambien el estado actual de la incidencia, agreguen los comentarios de la revisión y la fecha en que se ha realizado la revisión técnica.

## Eliminación de una incidencia

El sistema permite la eliminación de los incidentes desde la vista de la lista de estos, esto permite que si ha habido un error al crear la incidencia, o si creo más de un registro para un mismo accidente, se elimine sin problema del sistema, aunque se debe manejar con cuidado, debido a que no es recuperable una vez eliminado.