---
hide:
  - navigation
---

# UD5 · Desarrollo y despliegue de juegos 2D/3D en móviles

## Objetivos y criterios de evaluación

Esta unidad cierra el módulo con el **[RA5](../../guia/resultados-aprendizaje/ra5.md)** (*Desarrolla juegos 2D y 3D sencillos utilizando motores de juegos*, **25 %** del módulo) cubriendo `CE5a`–`CE5h`. Diseñarás e implementarás un videojuego 2D o 3D en **Godot 4.4**, incorporarás fondos, extensiones de manejo de escenas, materiales/shaders, audio reactivo, controles táctiles y exportación optimizada a Android documentando todo en un **GDD**.

---

## 1. Lógica de juego, escenas, materiales/shaders y audio (`CE5a`–`CE5e`)

<iframe class="anatomy-embed" src="../../assets/ud05/fisicas-shaders-audio-godot.html" loading="lazy"></iframe>

- **Lógica modular (`CE5a`):** utiliza una máquina de estados finitos (*Idle, Run, Jump, Hit*) para el jugador y un *Autoload* (`GameManager.gd`) para gestionar vidas, puntuación y transiciones entre escenas.
- **Objetos, fondos y extensiones (`CE5b`, `CE5c`):** emplea `TileMapLayer` y `Parallax2D` (en 2D) o `GridMap` y `WorldEnvironment` (en 3D), e integra extensiones útiles del AssetLib (p. ej. cámaras suaves o gestores de diálogo/transición).
- **Superficies y shaders (`CE5d`):** ajusta materiales PBR (`StandardMaterial3D`: *Albedo*, *Roughness*, *Metallic*, *Normal Map*) y pequeños shaders (`canvas_item` / `spatial`) para efectos de daño, agua o contorno.
- **Audio reactivo (`CE5e`):** separa buses `Musica` y `SFX` en `AudioServer`, usando OGG para música ambiental y WAV cortos con variación sutil de `pitch_scale` en saltos, impactos y recompensas.

---

## 2. Adaptación móvil, perfilado FPS y documentación GDD (`CE5f`, `CE5g`, `CE5h`)

<iframe class="anatomy-embed" src="../../assets/ud05/optimizacion-exportacion-movil.html" loading="lazy"></iframe>

Consulta la guía paso a paso de exportación APK/AAB en [Godot 4.4: exportación a Android y perfilado](../../recursos/manuales/godot4-android-export.md).

### Estructura recomendada del GDD (*Game Design Document*, `CE5h`)

1. **Concepto y mecánicas centrales** (*core loop*, objetivos, condiciones de victoria/derrota).
2. **Arquitectura de escenas y diagrama de estados** (árbol de nodos, señales y *Autoloads*).
3. **Controles y ergonomía móvil** (disposición táctil, resolución base y modo de escalado).
4. **Assets, materiales, shaders y audio** (licencias CC0/atribución y formatos de compresión).
5. **Resultados de pruebas y optimización** (FPS medios, *frame time*, *draw calls*, RAM en dispositivo real).

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD5](../../ejercicios/ud05.md)
  - [Ejercicio 1 · Lógica de juego, objetos interactivos, fondos y gestor de escenas](../../ejercicios/ud05.md#ej1-logica-objetos-fondos-escenas) (`CE5a`, `CE5b`)
  - [Ejercicio 2 · Extensiones de escena, materiales/shaders y sistema de audio por buses](../../ejercicios/ud05.md#ej2-extensiones-shaders-audio) (`CE5c`, `CE5d`, `CE5e`)
  - [Ejercicio 3 · Controles táctiles, exportación APK/AAB y pruebas en móvil real](../../ejercicios/ud05.md#ej3-adaptacion-tactil-exportacion-movil) (`CE5f`)
  - [Ejercicio 4 · Perfilado de rendimiento (FPS/draw calls/RAM) y documento GDD](../../ejercicios/ud05.md#ej4-perfilado-optimizacion-gdd) (`CE5g`, `CE5h`)
- **Manual complementario:** [Godot 4.4: exportación a Android y perfilado](../../recursos/manuales/godot4-android-export.md)
- **Vídeo recomendado:** [UD5 · Desarrollo y despliegue de juegos 2D/3D en móviles](../../recursos/videos.md#ud5-juegos-moviles)
