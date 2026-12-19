# Recent Apps iOS

Pantalla de apps recientes estilo iPhone para Android 11+ (probada en el diseño para ZTE Blade A36, Android 15).
Sin root, sin anuncios, sin compras. Kotlin + Views (sin Compose), solo `core-ktx` y `recyclerview`.

## Qué hace de verdad (sin root)

| Función | Cómo se logra | Estado |
|---|---|---|
| Saber qué app está abierta | `AccessibilityService` (eventos de ventana) | ✅ real |
| Vista previa de cada app | `AccessibilityService.takeScreenshot()` (API 30+) cuando la app está en pantalla | ✅ real |
| Fondo desenfocado | Captura de pantalla + `RenderEffect` blur (API 31+) | ✅ real |
| Tarjetas redondeadas, scroll horizontal, animaciones | RecyclerView + snap + escala por distancia al centro | ✅ real |
| Deslizar tarjeta hacia arriba para quitarla | `ItemTouchHelper` | ✅ real |
| Tocar tarjeta para abrir la app | `getLaunchIntentForPackage()` | ✅ real (abre la app; no restaura el estado exacto de su tarea) |
| Cerrar todo / cerrar una | `killBackgroundProcesses()` (permiso normal) | ⚠️ parcial: solo mata procesos en segundo plano; el sistema puede reiniciarlos |
| Lista inicial de apps | `UsageStatsManager` (opcional, Acceso de uso) | ✅ opcional |
| Abrir con botón de accesibilidad / tile de Ajustes rápidos | `AccessibilityButtonController` + `TileService` | ✅ real |

## Lo que NO se puede sin root (ni siendo launcher)

- **Reemplazar el botón/gesto de Recientes del sistema.** En Android eso lo controla el launcher por defecto. Esta app no es launcher, así que se abre con el botón de accesibilidad o el tile.
- **Obtener las vistas previas reales del sistema** (`getRecentTasks`/`TaskSnapshot` están restringidos a apps del sistema). Por eso se capturan las pantallas mientras usas cada app: una app que nunca viste con el servicio activo se muestra con su icono.
- **Capturar apps con `FLAG_SECURE`** (bancos, algunas de streaming): sale vacío o con icono.
- **Cerrar apps en primer plano** o apps de sistema protegidas.
- **Restaurar la tarea exacta**: se lanza la app y Android la trae al frente.

## Instalar el APK en el teléfono

1. Instala el APK.
2. Android 13+ bloquea accesibilidad para APKs instalados a mano: **Ajustes › Apps › Recent Apps iOS › ⋮ › Permitir ajustes restringidos** (hay un botón en la app).
3. **Ajustes › Accesibilidad › Recent Apps iOS › activar**, y activa el acceso directo (botón de accesibilidad).
4. Opcional: Acceso de uso (rellena la lista con las últimas 24 h).
5. Abre algunas apps, y luego pulsa el botón de accesibilidad o el tile «Recientes iOS».

## Compilar

**Android Studio:** `File › Open` en esta carpeta, esperar el sync y `Build › Build APK(s)`.
Si falta el wrapper, Android Studio usa Gradle 8.9 (ver `gradle/wrapper/gradle-wrapper.properties`). JDK 17.
APK: `app/build/outputs/apk/debug/app-debug.apk`.

**GitHub Actions:** sube la carpeta a un repositorio; `.github/workflows/build.yml` compila y publica el APK como artefacto.

> Nota: este proyecto se escribió sin poder compilarlo en el entorno del asistente (sin SDK ni internet). Si el primer build da algún error, mándame el log y lo corrijo.
