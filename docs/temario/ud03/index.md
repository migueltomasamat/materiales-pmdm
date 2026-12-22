---
hide:
  - navigation
---

# UD3 · Integración multimedia: CameraX, Media3 y animaciones

## Objetivos y criterios de evaluación

Esta unidad cubre el **[RA3](../../guia/resultados-aprendizaje/ra3.md)** (*Desarrolla programas que integran contenidos multimedia analizando y empleando las tecnologías y librerías específicas*, **20 %** del módulo) y sus criterios `CE3a`–`CE3h`. Integrarás captura con **CameraX**, conversión y transformación con **Media3 Transformer**, reproducción robusta con **Media3 ExoPlayer** y animaciones declarativas fluidas en **Jetpack Compose**.

---

## 1. Arquitectura multimedia, Media3 ExoPlayer y Transformer (`CE3a`–`CE3e`, `CE3g`)

<iframe class="anatomy-embed" src="../../assets/ud03/pipeline-multimedia-media3.html" loading="lazy"></iframe>

- **Captura y almacenamiento seguro (`CE3b`):** **CameraX** (`ImageCapture`, `VideoCapture`) y `MediaRecorder` / `AudioRecord`, guardando archivos mediante **`MediaStore`** (Scoped Storage) para que aparezcan en la galería del dispositivo sin solicitar permisos invasivos.
- **Conversión y procesamiento (`CE3c`, `CE3d`):** **`androidx.media3.transformer.Transformer`** convierte contenedores/códecs (p. ej. a H.264/MP4 o AAC/M4A), recorta intervalos (`ClippingConfiguration`) y aplica efectos de vídeo/audio acelerados por GPU.
- **Reproducción y control de eventos (`CE3e`, `CE3g`):** **`ExoPlayer`** gestiona streaming HLS/DASH y archivos locales, notificando estados (`STATE_BUFFERING`, `STATE_READY`, `STATE_ENDED`) y excepciones (`PlaybackException`) a través de `Player.Listener`.

---

## 2. CameraX y animaciones declarativas en Compose (`CE3b`, `CE3f`, `CE3h`)

<iframe class="anatomy-embed" src="../../assets/ud03/animaciones-camerax-eventos.html" loading="lazy"></iframe>

```kotlin
// Animación fluida basada en físicas (spring) sincronizada con el estado del reproductor
@Composable
fun BotonPlayAnimado(reproduciendo: Boolean, onToggle: () -> Unit) {
    val escala by animateFloatAsState(
        targetValue = if (reproduciendo) 1.12f else 1.0f,
        animationSpec = spring(dampingRatio = Spring.DampingRatioMediumBouncy),
        label = "escalaPlay"
    )
    FilledIconButton(
        onClick = onToggle,
        modifier = Modifier.size(64.dp).graphicsLayer(scaleX = escala, scaleY = escala)
    ) {
        Icon(if (reproduciendo) Icons.Default.Pause else Icons.Default.PlayArrow, contentDescription = "Reproducir o pausar")
    }
}
```

### Depuración multimedia (`CE3h`)

Verifica en **Android Profiler** y **Logcat** que al girar pantalla o cerrar la `Activity` se ejecuta `player.release()` (sin fugas de códecs `MediaCodec`), que el *Audio Focus* pausa el reproductor ante notificaciones/llamadas y documenta formatos soportados y permisos en el proyecto.

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD3](../../ejercicios/ud03.md)
  - [Ejercicio 1 · Captura de foto y vídeo con CameraX y almacenamiento en MediaStore](../../ejercicios/ud03.md#ej1-captura-camerax-mediastore) (`CE3a`, `CE3b`)
  - [Ejercicio 2 · Conversión de formato y efectos con Media3 Transformer](../../ejercicios/ud03.md#ej2-conversion-procesamiento-transformer) (`CE3c`, `CE3d`)
  - [Ejercicio 3 · Reproductor multimedia con Media3 ExoPlayer, eventos y control de errores](../../ejercicios/ud03.md#ej3-reproductor-media3-eventos) (`CE3e`, `CE3g`)
  - [Ejercicio 4 · Animaciones declarativas en Compose, perfilado de recursos y documentación](../../ejercicios/ud03.md#ej4-animaciones-compose-depuracion) (`CE3f`, `CE3h`)
- **Manual complementario:** [Integración práctica de CameraX y Media3](../../recursos/manuales/camerax-media3-guia.md)
- **Vídeo recomendado:** [UD3 · Integración multimedia: CameraX, Media3 y animaciones](../../recursos/videos.md#ud3-multimedia-media3)
