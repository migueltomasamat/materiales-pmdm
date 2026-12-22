---
hide:
  - navigation
---

# UD1 · Tecnologías móviles, Android Studio y ciclo de vida

## Objetivos y criterios de evaluación

Esta unidad cubre el **[RA1](../../guia/resultados-aprendizaje/ra1.md)** (*Aplica tecnologías de desarrollo para dispositivos móviles evaluando sus características y capacidades*, **15 %** del módulo) y sus criterios `CE1a`–`CE1h`. Analizarás las limitaciones reales de los dispositivos móviles, las plataformas actuales (**Kotlin + Jetpack Compose**, SwiftUI, Flutter, KMP), la clasificación por configuraciones y perfiles, la estructura de un proyecto Android y las pruebas sobre emuladores **AVD**.

---

## 1. Limitaciones móviles, plataformas y perfiles de dispositivo (`CE1a`, `CE1b`, `CE1d`, `CE1e`)

Desarrollar para dispositivos móviles exige diseñar bajo restricciones muy distintas a un servidor o PC de escritorio:

- **Limitaciones físicas y de entorno (`CE1a`):** autonomía de batería y *throttling* térmico, memoria RAM gestionada agresivamente por el sistema operativo, conectividad intermitente (5G/Wi-Fi/offline), pantallas táctiles de múltiples densidades y modelo estricto de permisos en tiempo de ejecución.
- **Tecnologías actuales (`CE1b`):** nativo **Android (Kotlin 2.1 + Jetpack Compose)** e **iOS (Swift + SwiftUI)**; multiplataforma compilado (**Flutter/Dart**, **Kotlin Multiplatform + Compose Multiplatform**) e híbrido (**React Native**).
- **Configuraciones y perfiles (`CE1d`, `CE1e`):** en Android moderno la clasificación de dispositivos combina nivel de API (`minSdk`/`targetSdk`), arquitectura de CPU (`arm64-v8a`), densidad de pantalla (`mdpi`–`xxxhdpi`), clase de tamaño de ventana (*Compact*, *Medium*, *Expanded*) y capacidades de hardware declaradas con `<uses-feature>` (cámara, BLE, NFC, Wear OS, Android TV, Automotive).

<iframe class="anatomy-embed" src="../../assets/ud01/arquitectura-android-compose.html" loading="lazy"></iframe>

---

## 2. Entorno Android Studio, estructura de proyecto y ciclo de vida (`CE1c`, `CE1f`, `CE1g`, `CE1h`)

Un proyecto Android con Gradle Kotlin DSL (`build.gradle.kts`) separa claramente:

- `AndroidManifest.xml`: registro de `Activity`, servicios, permisos y filtros de `Intent`.
- `src/main/java/...`: código **Kotlin** organizado en capas (`ui/`, `data/`, `model/`).
- `src/main/res/`: recursos adaptables (`values/strings.xml`, `values-night/`, `drawable/` vectoriales).
- `src/test/` y `src/androidTest/`: pruebas unitarias JVM y pruebas instrumentadas sobre emulador **AVD**.

<iframe class="anatomy-embed" src="../../assets/ud01/ciclo-vida-emuladores.html" loading="lazy"></iframe>

Consulta la configuración práctica de SDK, emuladores y comandos `adb` en [Android Studio, SDK, AVD y despliegue por ADB](../../recursos/manuales/android-studio-avd-adb.md).

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD1](../../ejercicios/ud01.md)
  - [Ejercicio 1 · Análisis de limitaciones móviles, tecnologías y perfiles de dispositivo](../../ejercicios/ud01.md#ej1-limitaciones-tecnologias-perfiles) (`CE1a`, `CE1b`, `CE1d`, `CE1e`)
  - [Ejercicio 2 · Instalación de Android Studio, creación de AVD y trazas Logcat](../../ejercicios/ud01.md#ej2-entorno-android-studio-avd) (`CE1c`, `CE1h`)
  - [Ejercicio 3 · Inspección y modificación funcional de una aplicación Compose existente](../../ejercicios/ud01.md#ej3-analisis-modificacion-app) (`CE1f`, `CE1g`, `CE1h`)
- **Manual complementario:** [Android Studio, SDK, AVD y despliegue por ADB](../../recursos/manuales/android-studio-avd-adb.md)
- **Vídeo recomendado:** [UD1 · Tecnologías móviles, Android Studio y ciclo de vida](../../recursos/videos.md#ud1-tecnologias-moviles)
