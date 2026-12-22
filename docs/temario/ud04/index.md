---
hide:
  - navigation
---

# UD4 · Arquitectura de videojuegos 2D/3D y motores

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA4](../../guia/resultados-aprendizaje/ra4.md)** (*Selecciona y prueba motores de juegos analizando la arquitectura de juegos 2D y 3D*, **15 %** del módulo) cubriendo `CE4a`–`CE4g`. Analizarás el *game loop*, los subsistemas internos de un motor moderno, las diferencias entre **Godot 4.4**, Unity, Unreal y libGDX, el grafo de escena espacial y el *pipeline* de renderizado 2D/3D.

---

## 1. Arquitectura de un videojuego y comparativa de motores (`CE4a`–`CE4d`)

<iframe class="anatomy-embed" src="../../assets/ud04/game-loop-motores-2d3d.html" loading="lazy"></iframe>

| Subsistemas de un motor | Responsabilidad principal | Ejemplo en Godot 4.4 |
| :--- | :--- | :--- |
| **Motor de renderizado** | Proyección 2D/3D, luces, sombras, materiales y shaders sobre Vulkan/GLES3 | `RenderingServer` (Forward+ / Mobile / Compatibility) |
| **Motor de física** | Gravedad, colisiones, *raycasting*, fricción y cuerpos rígidos | `GodotPhysics2D` / `Jolt Physics 3D` |
| **Sistema de escenas y scripting** | Árbol de nodos, señales, prefabs y lógica de juego | `SceneTree` + GDScript / C# |
| **Audio e Input** | Buses de mezcla, sonido 2D/3D espacial y mapeo de acciones táctiles/mando | `AudioServer` + `InputMap` |

---

## 2. Grafo de escena, representación espacial y proceso de render (`CE4e`, `CE4f`, `CE4g`)

<iframe class="anatomy-embed" src="../../assets/ud04/grafo-escena-render-3d.html" loading="lazy"></iframe>

Al analizar un juego existente (`CE4e`, `CE4g`) debemos identificar:

1. **Bloques funcionales:** pantalla de título, bucle principal de nivel, HUD (`CanvasLayer`), lógica de jugador/enemigos, sistema de puntuación/guardado y pantalla de fin de partida.
2. **Representación espacial:** coordenadas locales vs. globales, jerarquía padre-hijo en el grafo de escena, cámara (`Camera2D`/`Camera3D`) y capas de colisión.
3. **Proceso de renderizado (`CE4f`):** malla/sprite → transformación de vértices → *frustum culling* → iluminación/shader de fragmento → postprocesado y HUD.

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD4](../../ejercicios/ud04.md)
  - [Ejercicio 1 · Comparativa razonada de motores 2D/3D y anatomía del Game Loop](../../ejercicios/ud04.md#ej1-arquitectura-game-loop-motores) (`CE4a`, `CE4b`, `CE4c`, `CE4d`)
  - [Ejercicio 2 · Ingeniería inversa de un juego demo en Godot 4: bloques y grafo de escena](../../ejercicios/ud04.md#ej2-analisis-proyecto-grafo-escena) (`CE4e`, `CE4g`)
  - [Ejercicio 3 · Configuración de cámara, iluminación y pruebas de renderizado 2D/3D](../../ejercicios/ud04.md#ej3-renderizado-materiales-camara) (`CE4f`, `CE4g`)
- **Manual complementario:** [Godot 4.4: exportación a Android y perfilado](../../recursos/manuales/godot4-android-export.md)
- **Vídeo recomendado:** [UD4 · Arquitectura de videojuegos 2D/3D y motores](../../recursos/videos.md#ud4-motores-juegos)
