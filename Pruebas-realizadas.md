La documentación de las pruebas realizadas hasta la entrega 1 se encuentran:

- 35 pruebas de Backend, realizando pruebas de integración, pruebas de peticiones HTTP de GET, POST, PUT y DELETE de las distintas APIs que se tiene en el sistema (robots, incidentes y técnicos). Cada prueba tiene una descripción de la petición HTTP realizada, los datos de entrada, el resultado esperado y el resultado obtenido. Se comprueba tanto la respuesta HTTP, como los cambios realizados en la base de datos PostgreSQL.

- 12 pruebas de Frontend, realizando pruebas unitarias manuales con los botones, formularios y registros que están disponibles en el sistema. La documentación de la pruebas detalla una descripción de la prueba realizada, los pasos realizados en la prueba, el resultado esperado y el resultado obtenido. Se revisa componente por componente (render, estado, eventos) directamente en el navegador.

<details>
<summary>**Pruebas de Backend**</summary>

## Herramientas utilizadas

- mocha
- chai (assertions)
- supertest (cliente HTTP)
- pgAdmin (base de Datos). 

## Alcance y cobertura

- Módulos cubiertos: /api/robots, /api/incidentes, /api/tecnicos. 

- Cobertura: 26 casos ❯ 100 % de las rutas CRUD; incluye escenarios felices y errores por duplicados, claves foráneas y validaciones de dominio. 

##Detalle de las pruebas

1- Suite de pruebas de robots

| Caso de prueba | Datos de entrada (método+ruta+body) | Resultado esperado | Resultado obtenido |
| --- | :---: | --- | --- |
| `GET` / debería devolver lista de robots  | GET /api/robots  | **200 OK**, array ⊇ RBT-TestGet1, RBT-TestGet2  | **200 OK**, array contiene IDs sembrados  |
| a | a | a | a |
| a | a | a | a |
| a | a | a | a |
| a | a | a | a |
| a | a | a | a |
| a | a | a | a |
| a | a | a | a |
| a | a | a | a |
| a | a | a | a |
| a | a | a | a |

</details>