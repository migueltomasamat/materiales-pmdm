---
hide:
  - navigation
---

# Guía didáctica

## Presentación

El Módulo Profesional de **Programación Multimedia y Dispositivos Móviles (`0489`)** prepara al alumnado de **2.º de DAM** para diseñar, programar, probar y desplegar aplicaciones móviles nativas modernas en **Android (Kotlin + Jetpack Compose)**, integrar captura, procesamiento y reproducción multimedia (**CameraX y Media3**), y desarrollar videojuegos 2D/3D optimizados para dispositivos móviles con **Godot 4**.

## Características del módulo profesional

| Característica | Detalle |
| :--- | :--- |
| **Código oficial** | `0489` — Programación multimedia y dispositivos móviles |
| **Normativa de referencia** | Real Decreto 450/2010 (estatal) · Real Decreto 500/2024 · Orden 58/2012 (Comunitat Valenciana) |
| **Duración curricular** | 100 horas en el currículo de la Comunitat Valenciana (7 créditos ECTS) |
| **Distribución semanal** | 5 sesiones de 55 minutos en 2.º curso |
| **Ámbito profesional** | Desarrollo móvil nativo/multiplataforma, aplicaciones multimedia y videojuegos 2D/3D |

## Metodología y entregas

Las prácticas combinan **Android Studio** (emuladores AVD y despliegue real por ADB/Wi-Fi), arquitectura reactiva **MVVM + Unidirectional Data Flow**, pruebas instrumentadas y desarrollo iterativo de prototipos jugables en **Godot 4.4**.

!!! info "Gestión de entregas, plazos y avisos de grupo"
    Las entregas evaluables, plazos concretos, pruebas y avisos específicos de cada grupo se gestionan a través de **Aules**.

## Contenidos del módulo profesional

| Unidad | Título | RA asociado | Peso del RA | Boletín |
| :---: | :--- | :---: | :---: | :---: |
| **UD1** | [Tecnologías móviles, Android Studio y ciclo de vida](../temario/ud01/index.md) | [RA1](resultados-aprendizaje/ra1.md) | 15 % | [Boletín UD1](../ejercicios/ud01.md) |
| **UD2** | [Desarrollo de apps con Compose, redes y Room](../temario/ud02/index.md) | [RA2](resultados-aprendizaje/ra2.md) | 25 % | [Boletín UD2](../ejercicios/ud02.md) |
| **UD3** | [Integración multimedia: CameraX, Media3 y animaciones](../temario/ud03/index.md) | [RA3](resultados-aprendizaje/ra3.md) | 20 % | [Boletín UD3](../ejercicios/ud03.md) |
| **UD4** | [Arquitectura de videojuegos 2D/3D y motores](../temario/ud04/index.md) | [RA4](resultados-aprendizaje/ra4.md) | 15 % | [Boletín UD4](../ejercicios/ud04.md) |
| **UD5** | [Desarrollo y despliegue de juegos 2D/3D en móviles](../temario/ud05/index.md) | [RA5](resultados-aprendizaje/ra5.md) | 25 % | [Boletín UD5](../ejercicios/ud05.md) |

## Contenidos mínimos

| Unidad / RA | Contenidos mínimos exigibles |
| :---: | :--- |
| **UD1 · [RA1](resultados-aprendizaje/ra1.md)** *(15 %)* | Evaluar restricciones móviles (batería, red, permisos), configurar Android Studio + AVD, distinguir configuraciones/perfiles de dispositivo y modificar/probar apps existentes. |
| **UD2 · [RA2](resultados-aprendizaje/ra2.md)** *(25 %)* | Construir apps MVVM en **Kotlin + Jetpack Compose**, integrar conectividad inalámbrica/mensajería/HTTPS (`Retrofit`/`Ktor`), persistir con **Room**, probar en emulador y desplegar APK/AAB en dispositivo real. |
| **UD3 · [RA3](resultados-aprendizaje/ra3.md)** *(20 %)* | Capturar y procesar audio/imagen/vídeo (**CameraX**, **Media3 Transformer/ExoPlayer**), convertir formatos, programar animaciones fluidas en Compose y depurar eventos multimedia. |
| **UD4 · [RA4](resultados-aprendizaje/ra4.md)** *(15 %)* | Analizar el *game loop*, arquitectura ECS/nodos, comparar motores (**Godot 4**, Unity, libGDX), estudiar la representación espacial (grafo de escena) y ejecutar el *pipeline* de renderizado. |
| **UD5 · [RA5](resultados-aprendizaje/ra5.md)** *(25 %)* | Diseñar lógica, escenas, materiales/shaders, iluminación y audio en **Godot 4**, exportar e implantar en móvil (controles táctiles), perfilar rendimiento FPS y documentar el GDD. |

## Bibliografía recomendada

| Portada | Título | Autor/es | Editorial | Año | ISBN |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [![Portada PMDM Síntesis](../assets/bibliografia/cabrera-2024.svg){ .book-cover-thumb }](../recursos/bibliografia/cabrera-2024.md) | [**Programación multimedia y dispositivos móviles**](../recursos/bibliografia/cabrera-2024.md) | Jacinto D. Cabrera Rodríguez | Editorial Síntesis | 2024 | `978-84-1357-366-3` |
| [![Portada PMDM Android Garceta](../assets/bibliografia/lopez-2022.svg){ .book-cover-thumb }](../recursos/bibliografia/lopez-2022.md) | [**Programación multimedia y de dispositivos móviles. Android (2.ª ed.)**](../recursos/bibliografia/lopez-2022.md) | Iván López · María Pérez | Garceta Grupo Editorial | 2022 | `978-84-19034-11-3` |
| [![Portada Game Programming Patterns](../assets/bibliografia/nystrom-2014.svg){ .book-cover-thumb }](../recursos/bibliografia/nystrom-2014.md) | [**Game Programming Patterns**](../recursos/bibliografia/nystrom-2014.md) | Robert Nystrom | Genever Benning | 2014 | `978-0-9905829-0-8` |

## Evaluación

### Resultados de aprendizaje

| RA | Resultado de aprendizaje | Unidad | Peso en el módulo |
| :---: | :--- | :---: | :---: |
| [**RA1**](resultados-aprendizaje/ra1.md) | [Aplica tecnologías de desarrollo para dispositivos móviles evaluando sus características y capacidades.](resultados-aprendizaje/ra1.md) | [UD1](../temario/ud01/index.md) | **15 %** |
| [**RA2**](resultados-aprendizaje/ra2.md) | [Desarrolla aplicaciones para dispositivos móviles analizando y empleando las tecnologías y librerías específicas.](resultados-aprendizaje/ra2.md) | [UD2](../temario/ud02/index.md) | **25 %** |
| [**RA3**](resultados-aprendizaje/ra3.md) | [Desarrolla programas que integran contenidos multimedia analizando y empleando las tecnologías y librerías específicas.](resultados-aprendizaje/ra3.md) | [UD3](../temario/ud03/index.md) | **20 %** |
| [**RA4**](resultados-aprendizaje/ra4.md) | [Selecciona y prueba motores de juegos analizando la arquitectura de juegos 2D y 3D.](resultados-aprendizaje/ra4.md) | [UD4](../temario/ud04/index.md) | **15 %** |
| [**RA5**](resultados-aprendizaje/ra5.md) | [Desarrolla juegos 2D y 3D sencillos utilizando motores de juegos.](resultados-aprendizaje/ra5.md) | [UD5](../temario/ud05/index.md) | **25 %** |
| **Total** | **5 resultados de aprendizaje** | **5 UDs** | **100 %** |

### Criterios de evaluación

Utiliza el filtro por **RA** o el buscador para consultar los **40 criterios de evaluación** oficiales (`RD 450/2010`).

<div class="ce-filter-widget" data-ce-filter-widget>
  <div class="ce-filter-controls">
    <div class="ce-filter-pills" role="group" aria-label="Filtrar criterios por Resultado de Aprendizaje">
      <button type="button" class="ce-pill is-active" data-ra="ALL" aria-pressed="true">Todos (40)</button>
      <button type="button" class="ce-pill" data-ra="RA1" aria-pressed="false">RA1 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA2" aria-pressed="false">RA2 (25 %)</button>
      <button type="button" class="ce-pill" data-ra="RA3" aria-pressed="false">RA3 (20 %)</button>
      <button type="button" class="ce-pill" data-ra="RA4" aria-pressed="false">RA4 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA5" aria-pressed="false">RA5 (25 %)</button>
    </div>
    <div class="ce-filter-row">
      <input type="search" class="ce-search-input" placeholder="Buscar por código (ej. CE2f) o palabra clave..." aria-label="Buscar criterio de evaluación" />
      <div class="ce-summary" aria-live="polite">
        <span class="ce-badge">Criterios: <strong data-ce-count>40</strong></span>
        <span class="ce-badge">Peso en RA: <strong data-ce-ra-sum>—</strong></span>
        <span class="ce-badge">Peso global: <strong data-ce-global-sum>100,00 %</strong></span>
      </div>
    </div>
  </div>
  <div class="ce-ra-banner" hidden></div>
  <div class="ce-table-wrap">
    <table class="ce-table">
      <thead>
        <tr>
          <th>RA</th>
          <th>Código</th>
          <th>Criterio de evaluación</th>
          <th class="num">Peso en RA</th>
          <th class="num">Peso global</th>
        </tr>
      </thead>
      <tbody>
        <tr data-ra="RA1" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1a</td><td>Se han analizado las limitaciones que plantea la ejecución de aplicaciones en los dispositivos móviles.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1b</td><td>Se han identificado las tecnologías de desarrollo de aplicaciones para dispositivos móviles.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1c</td><td>Se han instalado, configurado y utilizado entornos de trabajo para el desarrollo de aplicaciones para dispositivos móviles.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1d</td><td>Se han identificado configuraciones que clasifican los dispositivos móviles en base a sus características.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1e</td><td>Se han descrito perfiles que establecen la relación entre el dispositivo y la aplicación.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1f</td><td>Se ha analizado la estructura de aplicaciones existentes para dispositivos móviles identificando las clases utilizadas.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1g</td><td>Se han realizado modificaciones sobre aplicaciones existentes.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1h</td><td>Se han utilizado emuladores para comprobar el funcionamiento de las aplicaciones.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="12.00" data-peso-global="3.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2a</td><td>Se ha generado la estructura de clases necesaria para la aplicación.</td><td class="num">12 %</td><td class="num">3,00 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="14.00" data-peso-global="3.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2b</td><td>Se han analizado y utilizado las clases que modelan ventanas, menús, alertas y controles para el desarrollo de aplicaciones gráficas sencillas.</td><td class="num">14 %</td><td class="num">3,50 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="10.00" data-peso-global="2.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2c</td><td>Se han utilizado las clases necesarias para la conexión y comunicación con dispositivos inalámbricos.</td><td class="num">10 %</td><td class="num">2,50 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="10.00" data-peso-global="2.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2d</td><td>Se han utilizado las clases necesarias para el intercambio de mensajes de texto y multimedia.</td><td class="num">10 %</td><td class="num">2,50 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="14.00" data-peso-global="3.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2e</td><td>Se han utilizado las clases necesarias para establecer conexiones y comunicaciones HTTP y HTTPS.</td><td class="num">14 %</td><td class="num">3,50 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="14.00" data-peso-global="3.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2f</td><td>Se han utilizado las clases necesarias para establecer conexiones con almacenes de datos garantizando la persistencia.</td><td class="num">14 %</td><td class="num">3,50 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="10.00" data-peso-global="2.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2g</td><td>Se han realizado pruebas de interacción usuario-aplicación para optimizar las aplicaciones desarrolladas a partir de emuladores.</td><td class="num">10 %</td><td class="num">2,50 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="8.00" data-peso-global="2.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2h</td><td>Se han empaquetado y desplegado las aplicaciones desarrolladas en dispositivos móviles reales.</td><td class="num">8 %</td><td class="num">2,00 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="8.00" data-peso-global="2.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2i</td><td>Se han documentado los procesos necesarios para el desarrollo de las aplicaciones.</td><td class="num">8 %</td><td class="num">2,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="10.00" data-peso-global="2.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3a</td><td>Se han analizado entornos de desarrollo multimedia.</td><td class="num">10 %</td><td class="num">2,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3b</td><td>Se han reconocido las clases que permiten la captura, procesamiento y almacenamiento de datos multimedia.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="12.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3c</td><td>Se han utilizado clases para la conversión de datos multimedia de un formato a otro.</td><td class="num">12 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3d</td><td>Se han utilizado clases para construir procesadores para la transformación de las fuentes de datos multimedia.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="12.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3e</td><td>Se han utilizado clases para el control de eventos, tipos de media y excepciones, entre otros.</td><td class="num">12 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3f</td><td>Se han utilizado clases para la creación y control de animaciones.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3g</td><td>Se han utilizado clases para construir reproductores de contenidos multimedia.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="10.00" data-peso-global="2.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3h</td><td>Se han depurado y documentado los programas desarrollados.</td><td class="num">10 %</td><td class="num">2,00 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4a</td><td>Se han identificado los elementos que componen la arquitectura de un juego 2D y 3D.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4b</td><td>Se han analizado los componentes de un motor de juegos.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4c</td><td>Se han analizado entornos de desarrollo de juegos.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4d</td><td>Se han analizado diferentes motores de juegos, sus características y funcionalidades.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4e</td><td>Se han identificado los bloques funcionales de un juego existente.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4f</td><td>Se han definido y ejecutado procesos de render.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4g</td><td>Se ha reconocido la representación lógica y espacial de una escena gráfica sobre un juego existente.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="14.00" data-peso-global="3.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5a</td><td>Se ha establecido la lógica de un nuevo juego.</td><td class="num">14 %</td><td class="num">3,50 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="12.00" data-peso-global="3.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5b</td><td>Se han creado objetos y definido los fondos.</td><td class="num">12 %</td><td class="num">3,00 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="12.00" data-peso-global="3.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5c</td><td>Se han instalado y utilizado extensiones para el manejo de escenas.</td><td class="num">12 %</td><td class="num">3,00 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="14.00" data-peso-global="3.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5d</td><td>Se han utilizado instrucciones gráficas para determinar las propiedades finales de la superficie de un objeto o imagen.</td><td class="num">14 %</td><td class="num">3,50 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="12.00" data-peso-global="3.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5e</td><td>Se ha incorporado sonido a los diferentes eventos del juego.</td><td class="num">12 %</td><td class="num">3,00 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="14.00" data-peso-global="3.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5f</td><td>Se han desarrollado e implantado juegos para dispositivos móviles.</td><td class="num">14 %</td><td class="num">3,50 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="12.00" data-peso-global="3.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5g</td><td>Se han realizado pruebas de funcionamiento y optimización de los juegos desarrollados.</td><td class="num">12 %</td><td class="num">3,00 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="10.00" data-peso-global="2.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5h</td><td>Se han documentado las fases de diseño y desarrollo de los juegos creados.</td><td class="num">10 %</td><td class="num">2,50 %</td></tr>
        <tr class="ce-empty-row" hidden>
          <td colspan="5">No hay criterios de evaluación que coincidan con el filtro seleccionado.</td>
        </tr>
      </tbody>
      <tfoot>
        <tr>
          <td colspan="3">Total visible</td>
          <td class="num" data-ce-foot-ra>—</td>
          <td class="num" data-ce-foot-global>100,00 %</td>
        </tr>
      </tfoot>
    </table>
  </div>
</div>

### Instrumentos de evaluación

| Instrumento | Descripción | Ficha |
| :--- | :--- | :---: |
| [**Pruebas objetivas**](instrumentos/pruebas-objetivas.md) | Pruebas prácticas en Kotlin/Compose, multimedia Media3 y lógica de escenas en Godot 4 | [Ver detalle](instrumentos/pruebas-objetivas.md) |
| [**Actividades entregables**](instrumentos/actividades-entregables.md) | Boletines prácticos, proyectos Android APK/AAB y prototipos jugables 2D/3D entregados en Aules/GitHub | [Ver detalle](instrumentos/actividades-entregables.md) |
| [**Observación directa**](instrumentos/observacion-directa.md) | Seguimiento diario del uso de Logcat/Profiler, gestión de permisos en tiempo de ejecución y optimización FPS | [Ver detalle](instrumentos/observacion-directa.md) |
| [**Exposiciones y defensa**](instrumentos/exposiciones.md) | Demostración en dispositivo físico o emulador de la app móvil y del juego 2D/3D desarrollado | [Ver detalle](instrumentos/exposiciones.md) |

## Contacto del profesor

| Campo | Información |
| :--- | :--- |
| **Docente** | Miguel Ángel Tomás Amat |
| **Centro** | IES Poeta Paco Mollà (Petrer) |
| **Correo electrónico** | `migueltomas.informatica@iespacomolla.es` |
| **GitHub** | [github.com/migueltomasamat](https://github.com/migueltomasamat) |
| **Tutorías y avisos de grupo** | Consultar horarios y convocatorias actualizadas en **Aules** |
