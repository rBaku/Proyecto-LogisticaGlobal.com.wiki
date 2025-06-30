La documentación de las pruebas realizadas hasta la entrega 1 se encuentran:

- 35 pruebas de Backend, realizando pruebas de integración, pruebas de peticiones HTTP de GET, POST, PUT y DELETE de las distintas APIs que se tiene en el sistema (robots, incidentes y técnicos). Cada prueba tiene una descripción de la petición HTTP realizada, los datos de entrada, el resultado esperado y el resultado obtenido. Se comprueba tanto la respuesta HTTP, como los cambios realizados en la base de datos PostgreSQL.

- 12 pruebas de Frontend, realizando pruebas unitarias manuales con los botones, formularios y registros que están disponibles en el sistema. La documentación de la pruebas detalla una descripción de la prueba realizada, los pasos realizados en la prueba, el resultado esperado y el resultado obtenido. Se revisa componente por componente (render, estado, eventos) directamente en el navegador.

<details>
<summary>Pruebas de Backend</summary>

## Herramientas utilizadas

- mocha
- chai (assertions)
- supertest (cliente HTTP)
- pgAdmin (base de Datos). 

## Alcance y cobertura

- **Módulos cubiertos**: */api/robots*, */api/incidentes*, */api/tecnicos*. 

- **Cobertura**: *26 casos* ❯ 100 % de las rutas CRUD; incluye escenarios felices y errores por duplicados, claves foráneas y validaciones de dominio. 

##Detalle de las pruebas

1- **Suite de pruebas de robots**

| Caso de prueba | Datos de entrada (método+ruta+body) | Resultado esperado | Resultado obtenido |
| --- | :---: | --- | --- |
| `GET` / debería devolver lista de robots | GET /api/robots | **200 OK**, array ⊇ RBT-TestGet1, RBT-TestGet2 | **200 OK**, array contiene IDs sembrados  |
| `GET` /:id debería devolver un robot existente | GET /api/robots/RBT-TestGet1 | **200 OK**, objeto con id, name, is_operational | **200 OK**, objeto correcto  |
| `POST` / debería crear un nuevo robot correctamente | POST /api/robots { id:'RBT-TestCreate', name:'Robot Gamma', is_operational:true } | **201 Created** + body ⊇ payload | **201 Created** + body coincide |
| `POST` / debería fallar si se intenta insertar un robot con un ID duplicado | POST mismo id que ya existe | **4 xx (409/400)** + error | **409 Conflict** + error |
| `POST` / debería fallar si falta el campo id | POST { name:'Faltante de ID', is_operational:true } | **400 Bad Request** | **400 Bad Request** |
| `POST` / debería fallar si falta el campo name | POST { id:'RBT-SinName', is_operational:true } | **400 Bad Request** | **400 Bad Request** |
| `PUT` /:id debería actualizar un robot existente | PUT /api/robots/RBT-TestGet1 { name:'Robot Beta', is_operational:false } | **200 OK** + cambios reflejados | **200 OK** + cambios aplicados |
| `PUT` /:id debería devolver 404 si el robot no existe | PUT /api/robots/NO-EXISTE … | **404 Página No encontrada** | **404 Página No encontrada** |
| `DELETE` /:id debería eliminar un robot existente | DELETE /api/robots/RBT-TestDelete | **204 No Content** | **204 No Content** + GET posterior no lo encuentra |
| `DELETE` /:id debería devolver 404 si el robot no existe | DELETE /api/robots/NO-EXISTE  | **404 Página No encontrada** | **404 Página No encontrada** |
| a | a | a | a |

</details>