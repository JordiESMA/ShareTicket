# Datos en Cloud Firestore

Esta descripción refleja las consultas y escrituras presentes en `FirestoreRepository`. Los datos reales dependen del proyecto Firebase configurado en `app/google-services.json`.

## Colecciones usadas

### `users`

El documento principal usa el UID de Firebase como identificador. Al iniciar sesión se guardan `name` y `email`. Dentro de cada usuario se usa la subcolección `friends`.

Un documento de `users/{uid}/friends/{friendId}` guarda:

| Campo | Uso |
| --- | --- |
| `email` | Correo del amigo |
| `alias` | Apodo opcional guardado por el usuario |

Para construir el ID del documento de amistad, el código sustituye los puntos del correo por guiones bajos.

### `friend_requests`

Las solicitudes se guardan con un ID generado por Firestore y los campos `id`, `fromEmail`, `toEmail` y `status`. El estado inicial es `pending`; al responder se actualiza a `accepted` o `rejected`.

### `tickets`

El documento del ticket guarda `title`, `createdBy`, `sharedWith` e `items`. `createdBy` contiene el UID del creador y `sharedWith` es una lista de correos que pueden consultar ese ticket. Para obtener los tickets, el repositorio busca los documentos cuyo `sharedWith` contiene el correo actual.

Los artículos gestionados por las pantallas están en la subcolección `tickets/{ticketId}/items`. Sus campos son `name`, `isCompleted`, `addedBy` y `category`. Si no se indica categoría, el repositorio usa `General`.

## Operaciones disponibles desde el repositorio

- Guardar y consultar datos básicos de usuario.
- Enviar solicitudes de amistad, consultar las pendientes y aceptarlas o rechazarlas.
- Consultar amigos, guardar alias y resolver alias a correo.
- Crear tickets, consultar los compartidos y añadir personas a `sharedWith`.
- Crear artículos, consultarlos, cambiar su estado y eliminarlos.

## Observaciones

- La pantalla obtiene los artículos desde la subcolección `items`. La clase alternativa `FireBaseRepository` de `data/model/FireBase.kt` guarda una lista de artículos dentro del documento del ticket; es un flujo distinto y las pantallas no la usan.
- Las funciones del repositorio suelen capturar errores y devolver `false`, `null`, una lista vacía o un mensaje. La interfaz presenta mensajes sencillos, pero no hay una capa de resultados tipados para detallar cada error.
- La configuración y las reglas de seguridad de Firestore se administran en Firebase; no hay archivos de reglas en el proyecto que permitan documentarlas aquí.
