Debido a que el sistema requiere diferenciar entre técnicos y supervisores de la empresa, pues tienen distintas responsabilidades y deben realizar distintas acciones en el sistema, se ha implementado un sistema de login previo a la página inicial del sistema, sus características son las siguientes:

- Hay 4 tipos de cuentas en el sistema, **admin**, **supervisor**, **jefe de turno** y **técnico**.

- Se permite crear una nueva cuenta, los datos de cada usuario son un *nombre de usuario*, *email*, *contraseña*, *rol* y *nombre completo*. Cada cuenta tiene un **nombre de usuario** y **correo** único, a la hora de crear la cuenta, el sistema notifica si ya le pertenecen a otra cuenta. Para crear, editar y eliminar una cuenta, se debe tener una cuenta del tipo **admin**, pues solo este tipo de usuario puede acceder a la página para administrar usuarios.

- Las contraseñas están encriptadas en el sistema, para dar una capa de protección al sistema de cuentas y los datos personales que tienen de los empleados de la empresa.

- Hay páginas del sistema web que solo pueden ser accedidas con cierto rol, por ejemplo, solo se puede acceder al sistema de manejo de usuarios si se tiene una cuenta del tipo administrador.

- Al intentar acceder con una cuenta al sistema, se notifica si se ha equivocado en el usuario o contraseña, si se logra entrar, el acceso al sistema durará una hora hasta que se deba acceder con una cuenta nuevamente. Se puede deslogear en cualquier momento del sistema y se tendrá que acceder nuevamente mediante el login.