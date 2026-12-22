# Android Studio, SDK, AVD y despliegue por ADB

## 1. Requisitos base

- **Android Studio** (última versión estable) con **Android SDK API 35/36**, **Build-Tools**, **Platform-Tools (`adb`)** y **Android Emulator** con aceleración por hardware (KVM en Linux, HVF en macOS, WHPX en Windows).

## 2. Comandos útiles de `adb`

```bash
adb devices                     # Listar dispositivos físicos y emuladores activos
adb install -r app-debug.apk    # Instalar / actualizar APK en dispositivo
adb logcat *:E                  # Filtrar errores en tiempo real
adb shell dumpsys meminfo es.iespacomolla.miapp  # Inspeccionar uso de RAM
```

## 3. Empaquetado firmado (APK y AAB)

- **APK** (*Android Package*): útil para distribución directa y pruebas en aula.
- **AAB** (*Android App Bundle*): formato obligatorio para publicación en Google Play (genera APKs optimizados por densidad y ABI).

[&larr; Volver a Manuales prácticos](index.md)
