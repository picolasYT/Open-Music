# Open Music — Noche coral

Referencia elegida: Raycast, “Midnight command center, coral neon”, en Refero Styles:
https://styles.refero.design/style/3b6a17f0-3bdf-418c-a95e-0b89e5a8b2f8

Interpretación propia para una aplicación musical: negro #040506, paneles #111214, texto #f4f4f5, secundarios #a1a2a8 y coral #ff6363. Acciones principales en blanco. Los detalles coral aparecen en la marca, favoritos y estados activos del reproductor. Las carátulas aportan color editorial.

Tipografía nativa sans/medium, titulares amplios, microetiquetas con tracking y retícula de 8 dp. Paneles con radios de 18 dp y bordes discretos. Navegación inferior con cuatro destinos; minirreproductor persistente y reproductor completo con arte de tapa protagonista. Las transiciones usan alpha y animaciones nativas del sistema.

No se copian el logo ni los recursos de Spotify o Raycast. El logo de Open Music es una forma de onda vectorial propia. Las composiciones abstractas se dibujan localmente; las portadas reales provienen de los proveedores o de los archivos importados.


## Apariencia — Nuevo

En Ajustes → Apariencia se puede alternar entre **Clásico** (Noche coral, predeterminado para instalaciones existentes) y **Nuevo**. La preferencia local se conserva al cerrar la aplicación. El cambio reconstruye las vistas sin recrear la actividad ni desconectar el controlador de audio.

El nuevo diseño toma como referencias la jerarquía de portadas y navegación musical de Spotube y Sonora, con una identidad propia: tinta #0C1013, superficies #171E22, texto #F3F5F4 y acento menta #A8ECD4. Carátulas reales, carrusel de historial, mix destacado, minirreproductor tonal, navegación con indicador de selección y reproductor de portada ampliada. Las pantallas y menús siguen siendo Android nativos; no hay dependencias nuevas. Se mantiene el diseño individual de cada perfil y sus datos.

La prueba de dispositivo `CustomizationDeviceTest.appearanceSwitchesAndSurvivesRelaunch` verifica ambos modos, persistencia y que no se crea otro controlador al cambiar. Capturas de ajustes en los artefactos de CI.
