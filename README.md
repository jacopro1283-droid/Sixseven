# COMETOS OS V2 — Native Android Launcher

COMETOS OS V2 es un launcher nativo de Android construido en **Kotlin** y **Jetpack Compose** con estética inspirada en **Liquid Glass**, optimizado para dispositivos de gama media como **Moto G72 (Android 13)**.

## Alcance y límites técnicos de Android
COMETOS OS V2 es una aplicación de pantalla de inicio (`android.intent.category.HOME`), **no es una ROM personalizada ni modifica el sistema operativo base**:
- **Selección como launcher:** Se establece desde *Ajustes del sistema > Aplicaciones > Aplicaciones predeterminadas > App de inicio*.
- **Widgets:** Utiliza `AppWidgetHost` y `AppWidgetManager` oficiales.
- **Notificaciones y Dynamic Island:** La lectura de notificaciones externas requiere que el usuario habilite manualmente el acceso especial `NotificationListenerService`. La superposición sobre otras aplicaciones requiere `SYSTEM_ALERT_WINDOW` y ofrece un modo integrado dentro del launcher si no se concede.
- **Control Center:** Opera mediante APIs públicas. Para ajustes protegidos por Android (Wi-Fi, Datos móviles, Modo avión, NFC), abre los paneles oficiales del sistema (`Settings.Panel` o `Settings`).
- **Lock Screen Experience:** Proporciona una experiencia visual interna y modo Ambient dentro de la app; no reemplaza ni intercepta el `Keyguard` de seguridad de Android.

## Compilación
```bash
./gradlew assembleDebug
./gradlew testDebugUnitTest
```
