# Visión general y arquitectura

## Flujo de la aplicación

`MainActivity` inicia Compose y aplica `ShareTicketTheme`. `AppNavigation` crea el controlador de navegación y comprueba si Firebase tiene un usuario autenticado:

1. Sin sesión, muestra `LoginScreen`.
2. Tras iniciar sesión correctamente, navega a `TicketsScreen`.
3. Al seleccionar un ticket, abre `TicketDetailScreen` con su identificador.
4. Al cerrar sesión, vuelve a la pantalla de acceso.

Las pantallas están implementadas como funciones composables. Mantienen estado local con `remember` y lanzan operaciones suspendidas desde coroutines. Los datos se vuelven a consultar mediante acciones de actualización; el código de las pantallas no mantiene una escucha en tiempo real de Firestore.

## Partes principales

- **Autenticación:** `AuthRepository` obtiene las credenciales de Google usando Credential Manager, autentica al usuario en Firebase y guarda sus datos básicos a través de `FirestoreRepository`.
- **Lista y amistades:** `TicketsScreen` muestra tickets compartidos con el usuario y permite crear tickets, enviar o responder solicitudes de amistad y gestionar alias.
- **Detalle:** `TicketDetailScreen` obtiene artículos y permite añadirlos por categoría, cambiar su estado de completado, borrarlos y compartir el ticket.
- **Persistencia:** `FirestoreRepository` agrupa las lecturas y escrituras de Firestore. Las pantallas llaman a este repositorio directamente.
- **Modelos:** `TicketItem.kt` define los artículos; el repositorio también declara los modelos `Ticket`, `Friend` y `FriendRequest` que usan las pantallas. Existe además `data/model/Ticket.kt`, otro modelo de ticket.

## Organización del código

```text
app/src/main/java/com/shareticket/app/
├── MainActivity.kt
├── navigation/       # Navegación entre las pantallas
├── data/
│   ├── model/        # Modelos de datos
│   └── repository/   # Acceso a Firebase Authentication y Firestore
└── ui/
    ├── components/   # Componentes reutilizables
    ├── screens/      # Login, lista de tickets y detalle
    └── theme/        # Colores, tipografía y tema Compose
```

`data/model/FireBase.kt` contiene otra implementación llamada `FireBaseRepository`, con operaciones básicas de tickets y artículos almacenados dentro del documento. Las pantallas actuales usan `FirestoreRepository`; por eso, esa clase alternativa no participa en el flujo de interfaz descrito arriba.

## Decisiones visibles en el código

- La interfaz usa Compose y Material 3 en lugar de layouts XML.
- La navegación está concentrada en `AppNavigation` y usa rutas para login, lista y detalle.
- El acceso a Firebase está separado de la presentación en repositorios.
- Las operaciones de Firebase están declaradas como funciones `suspend` y usan `await()` para trabajar con coroutines.
- La aplicación arranca con un tema oscuro propio (`ShareTicketTheme`).
