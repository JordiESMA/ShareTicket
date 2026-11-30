# Configuración y ejecución

## Requisitos

- Android Studio compatible con el Android Gradle Plugin del proyecto.
- JDK 25: el Gradle Wrapper solicita esta versión para el daemon.
- Android SDK. La app declara `minSdk 24` y `compileSdk 37`.
- Proyecto Firebase con Authentication (proveedor Google) y Cloud Firestore.
- Emulador o dispositivo Android. Para instalar desde consola también hace falta ADB.

## Configurar Firebase

1. Registra en Firebase una app Android con el identificador `com.shareticket.app`.
2. Activa Google en Authentication y configura Cloud Firestore.
3. Añade las huellas de firma necesarias a la app Firebase. Para consultar la firma de depuración desde Windows:

   ```powershell
   .\gradlew.bat signingReport
   ```

4. Descarga el `google-services.json` correspondiente y colócalo en `app/google-services.json`.
5. Comprueba que el archivo pertenece al proyecto Firebase que quieres usar antes de compilar.

El repositorio incluye actualmente `app/google-services.json`. Si no corresponde a tu instancia Firebase, sustitúyelo por el archivo adecuado. No publiques credenciales privadas.

## Abrir y ejecutar

Abre la carpeta raíz en Android Studio, espera a que termine la sincronización de Gradle, selecciona un emulador o dispositivo y pulsa **Run**.

Para generar una APK de depuración desde la raíz del proyecto:

```bash
# Windows
./gradlew.bat assembleDebug

# Linux o macOS
./gradlew assembleDebug
```

El resultado se genera en `app/build/outputs/apk/debug/app-debug.apk`. Con un dispositivo conectado y ADB disponible, se puede instalar con:

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## Uso básico

1. Inicia sesión con Google.
2. En **Mis Tickets**, crea una lista y ábrela.
3. Añade artículos y, si quieres, asígnales una categoría. Puedes marcarlos como completados o eliminarlos.
4. Para compartir, envía una solicitud de amistad al otro usuario y, cuando esté agregado, comparte el ticket usando su correo o alias.

La app incluye botones para volver a consultar los datos. La interfaz no se actualiza mediante listeners en tiempo real.
