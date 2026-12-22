# Integración práctica de CameraX y Media3

```kotlin
// build.gradle.kts (módulo app)
dependencies {
    val media3Version = "1.5.1"
    implementation("androidx.media3:media3-exoplayer:$media3Version")
    implementation("androidx.media3:media3-ui:$media3Version")
    implementation("androidx.media3:media3-transformer:$media3Version")

    val cameraxVersion = "1.4.1"
    implementation("androidx.camera:camera-camera2:$cameraxVersion")
    implementation("androidx.camera:camera-lifecycle:$cameraxVersion")
    implementation("androidx.camera:camera-view:$cameraxVersion")
}
```

- Declara `<uses-permission android:name="android.permission.CAMERA"/>` en `AndroidManifest.xml` y solicítalo en tiempo de ejecución mediante `rememberLauncherForActivityResult(ActivityResultContracts.RequestPermission())`.
- Libera siempre `ExoPlayer.release()` en `DisposableEffect` / `onStop()` para evitar fugas de decodificadores de hardware.

[&larr; Volver a Manuales prácticos](index.md)
