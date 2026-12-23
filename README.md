# Pruebas de API con Postman y Newman

Colección de Postman para la API pública de práctica [Swagger Petstore](https://petstore.swagger.io/), del curso Calidad del Software (SC-405, Universidad Fidélitas).

| Petición | Método | Validaciones |
|---|---|---|
| Crear Mascota | POST `/pet` | Código 200 o 201 y nombre correcto |
| Consultar Mascotas Disponibles | GET `/pet/findByStatus` | Ninguna todavía |
| Actualizar mascota | PUT `/pet` | Ninguna todavía |
| Eliminar mascota | DELETE `/pet/123456` | Ninguna todavía |

Los datos salen de `mascotas.csv`: la colección corre una vez por cada fila.

## Ejecución

Requiere Node.js.

```bash
npx newman run Petstore_API_Tests.postman_collection.json -e Petstore.postman_environment.json -d mascotas.csv
```

Resultado esperado: 3 iteraciones, 12 peticiones y 6 validaciones sin fallos.

## Notas

- La API es pública y compartida, así que sus datos cambian y puede fallar por momentos.
- Pendiente: agregar validaciones a GET, PUT y DELETE.
