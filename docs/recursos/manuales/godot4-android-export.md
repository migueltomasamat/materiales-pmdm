# Godot 4.4: exportación a Android y perfilado

## 1. Configuración de exportación Android

1. Instala **OpenJDK 17+** y **Android SDK Command-line Tools**.
2. En Godot 4: `Editor → Ajustes del Editor → Exportar → Android` y apunta al directorio del Android SDK y al keystore de depuración (`debug.keystore`).
3. En `Proyecto → Exportar → Añadir → Android`, selecciona **Renderer Mobile (Vulkan)** o **Compatibility (GLES3)** para máxima compatibilidad en dispositivos de gama media/baja, activa **ARM64-v8a** y exporta APK o AAB.

## 2. Checklist de optimización móvil

- Objetivo estable: **60 FPS** (< 16,6 ms por fotograma en el Profiler de Godot).
- Reduce *draw calls* usando **atlas de texturas**, compresión **ETC2/ASTC** y *object pooling* para proyectiles/partículas.
- Revisa el tamaño de zonas táctiles (mínimo `48 × 48 dp`) y configura `stretch/mode = canvas_items` para adaptarse a distintas relaciones de aspecto.

[&larr; Volver a Manuales prácticos](index.md)
