<p align="center">
  <img src="media/banner.jpg" alt="Parasite Eve II HD Remaster" width="820">
</p>

<p align="center">
  <b>Una versión nativa para PC de Parasite Eve II, reconstruida a partir del juego original de PlayStation y remasterizada en alta definición.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/estado-beta%200.1.1-2ee6d2?style=for-the-badge" alt="Estado: beta 0.1.1">
  <img src="https://img.shields.io/badge/plataforma-Windows%20%7C%20Linux%20%2F%20Steam%20Deck-1f6feb?style=for-the-badge" alt="Plataforma: Windows, Linux y Steam Deck">
  <img src="https://img.shields.io/badge/proyecto%20fan-sin%20%C3%A1nimo%20de%20lucro-555?style=for-the-badge" alt="Proyecto fan sin ánimo de lucro">
</p>

<p align="center">
  <a href="README.md">🇬🇧 Read in English</a>
</p>

---

## Sobre el proyecto

**Parasite Eve II HD Remaster** trae el clásico survival horror de Square del año 2000 a los PC actuales.

Es una **versión nativa de PC** del juego, lo que permite mejorarlo desde dentro: 3D más nítido, geometría estable, fondos
prerrenderizados en alta resolución, modelos HD y un pack de texturas completamente remasterizado.

Este repositorio es la **casa pública del proyecto**: novedades, capturas, versiones y avisos de fallos. No contiene
código fuente ni datos del juego.

> 🎮 **Beta pública 0.1.1** para Windows y Linux / Steam Deck: descárgala en [Releases](https://github.com/faligame/Parasite-Eve-2-HD-Remaster/releases/latest).
> Necesitas tus propios discos originales (versión USA).
>
> ⭐ Dale una **estrella** y pulsa 👁️ **Watch** para seguir el desarrollo.

---

## Capturas (versión 0.1.1)

<table>
  <tr>
    <td><img src="media/screenshots/v011/09_hd_akropolis_lobby.jpg" alt="Vestíbulo de Akropolis"></td>
    <td><img src="media/screenshots/v011/11_hd_pierce_douglas.jpg" alt="Pierce y Douglas en el taller"></td>
    <td><img src="media/screenshots/v011/12_hd_shelter_e49.jpg" alt="Refugio, sector E49"></td>
  </tr>
  <tr>
    <td><img src="media/screenshots/v011/13_hd_cafeteria_stranger.jpg" alt="Cafetería con el Odd Stranger"></td>
    <td><img src="media/screenshots/v011/14_hd_dryfield_junkyard.jpg" alt="Desguace de Dryfield"></td>
    <td><img src="media/screenshots/v011/15_hd_shelter_depot.jpg" alt="Depósito del refugio"></td>
  </tr>
</table>

## Novedades de la 0.1.1: antes y después

<p align="center">Izquierda 0.1.0, derecha 0.1.1.</p>

<table>
  <tr>
    <td align="center" width="50%"><img src="media/comparisons/v011/01_bridge_door_before_after.jpg" alt="Puerta del puente de Akropolis"><br><b>Puerta del puente de Akropolis</b></td>
    <td align="center" width="50%"><img src="media/comparisons/v011/08_inventory_items_before_after.jpg" alt="Los 121 objetos del inventario, rehechos"><br><b>Los 121 objetos del inventario, rehechos</b></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="media/comparisons/v011/05_kyle_face_before_after.jpg" alt="Kyle, sin el corte en la cara"><br><b>Kyle, sin el corte en la cara</b></td>
    <td align="center" width="50%"><img src="media/comparisons/v011/03_stranger_texture_before_after.jpg" alt="Ojos del Stranger, sin recuadros"><br><b>Ojos del Stranger, sin recuadros</b></td>
  </tr>
</table>

## Antes y después

<table>
  <tr>
    <td align="center"><img src="media/comparisons/01_background.webp" alt="Fondo: PS1 original frente a HD"><br><b>Fondos</b></td>
    <td align="center"><img src="media/comparisons/02_characters.webp" alt="Personajes: PS1 original frente a HD"><br><b>Personajes</b></td>
  </tr>
  <tr>
    <td align="center"><img src="media/comparisons/03_menu.webp" alt="Menú: PS1 original frente a HD"><br><b>Menús y HUD</b></td>
    <td align="center"><img src="media/comparisons/04_geometry.webp" alt="Geometría: temblor de PS1 frente a geometría estable"><br><b>Geometría estable</b></td>
  </tr>
</table>

## Menús dentro del juego

Las opciones del Remaster se dibujan con los paneles, marcos, letras y cursor del propio juego, para que parezcan parte del original.

<table>
  <tr>
    <td align="center"><img src="media/screenshots/10_extra_options.png" alt="Menú de opciones del Remaster"><br><b>Opciones del Remaster</b><br>Dentro del menú <b>Option</b> del propio juego</td>
  </tr>
</table>

## Panorámico

Modo 16:9 opcional: la escena ocupa toda la pantalla, los cuadros de texto y los menús se quedan exactamente donde estaban
y el HUD va a las esquinas de la pantalla o se queda en su sitio 4:3.

<table>
  <tr>
    <td><img src="media/screenshots/12_widescreen1.png" alt="Panorámico: armería del MIST"></td>
    <td><img src="media/screenshots/13_widescreen2.png" alt="Panorámico"></td>
    <td><img src="media/screenshots/14_widescreen3.png" alt="Panorámico: Dryfield"></td>
  </tr>
</table>

## Texto en HD

<table>
  <tr>
    <td align="center" width="50%"><img src="media/screenshots/15_hdtext_en.png" alt="Letras de los diálogos en HD"><br><b>Letras de los diálogos en HD</b></td>
    <td align="center" width="50%"><img src="media/screenshots/16_hdtext_jap.png" alt="Menús japoneses en HD"><br><b>Menús y nombres de objetos en japonés en HD</b></td>
  </tr>
</table>

---

## Características

### 🖥️ Versión nativa para PC
- **Juego nativo de PC** para Windows y Linux / Steam Deck, con un único motor para los seis idiomas.
- **Renderizador Vulkan** (hace falta una tarjeta gráfica con **Vulkan 1.1**; si la tuya no lo tiene, el juego y el
  lanzador te lo dicen con claridad, en tu idioma).
- **Alta resolución interna**: la escala 3D va de x1 a **x12** (3840×2880 internos) y la resolución de salida de
  1280×720 a **5120×2880**, con valores preparados para **Steam Deck (1280×800)** y monitores **ultrapanorámicos**.
- **Precisión de geometría**: se acabaron los polígonos que tiemblan y las texturas que se deforman, y un
  recorte de polígonos preciso para que los personajes lejanos no pierdan triángulos.
- **Buffer de profundidad y tapado de grietas**: los modelos 3D ya no parpadean ni muestran costuras entre sus
  polígonos a alta resolución.
- **60 FPS** (experimental): la lógica sigue a sus 30 FPS originales, pero cada polígono 3D tiene un fotograma
  intermedio a medio camino entre dos fotogramas del juego. Personajes y enemigos se mueven a 60 FPS sin retraso
  añadido; texto, HUD, vídeos y cambios de cámara quedan intactos.
- **Antialiasing FXAA** sobre la imagen del juego, sin emborronar textos, menús ni vídeos.
- **Panorámico 16:9** (opcional): la escena 4:3 se amplía hasta llenar la pantalla, recortando un poco arriba y
  abajo, y cada cámara tiene su propio encuadre para que no se corten cabezas ni pies. Los cuadros de texto, el menú
  de pausa y la pantalla de examinar objetos conservan su sitio y tamaño 4:3; el HUD va a las esquinas o se queda en
  4:3, como prefieras. El modo 4:3 queda intacto.
- **Pantalla completa sin parpadeos**, que nunca cambia el modo de vídeo del monitor.
- **Contador de FPS** en la esquina superior izquierda (los FPS a los que debe ir y a los que va); se quita en
  Option → Gráficos.
- **Cargas rápidas**: las salas y las partidas cargan en una fracción del tiempo, y las pantallas de fecha y lugar se
  saltan con ✕, ○ o START.
- **Avisar de fallos desde el juego**: pulsa **F8** (o **L1 + R1 + SELECT**) para pausar y guardar una captura con el
  sitio exacto del juego, lista para enviarla como issue de GitHub. Si el juego llega a cerrarse, prepara el informe
  por ti.

### 📦 Instalador: tus discos, tu juego
- **PE2Launcher** instala el juego desde **tus propios discos** (versión USA, .cue/.bin): comprueba que son los
  discos originales y los copia a la carpeta del juego.
- Descarga el **pack HD**, que va **cifrado y solo abre con tus discos**. Ni el programa ni el pack contienen datos
  de los discos.
- También busca actualizaciones (al actualizar no vuelve a pedir los discos ni el pack), verifica o repara la
  instalación y desinstala. Recuerda dónde instalaste el juego, también en la tarjeta SD de la Steam Deck.

### ⚙️ Opciones del Remaster
- Dentro del menú **Option** del propio juego, en tres pestañas: **Gráficos**, **Mejoras** y **Extras**, dibujadas
  con los paneles, marcos y cursor del juego y traducidas a seis idiomas.
- **Modo Original**: el juego tal cual era en PlayStation, con filtro nítido o suave para texturas y vídeos y
  scanlines opcionales. **Modo HD**: todas las mejoras activadas.
- **Gráficos**: idioma, modo, resolución (15 valores, de 720p a 5K), escala 3D (de x1 a x12, con el tamaño interno),
  pantalla completa, FXAA y el contador de FPS.
- **Mejoras**: texturas HD, vídeos HD, 60 FPS, panorámico y posición del HUD, la barra de vida de los enemigos y las
  opciones del modo moderno (rueda de Energía Parásita y menú de objetos sin pausa, resultados rápidos del combate).
- **Extras**: todos los modos de juego desde el principio (Replay, Bounty, Scavenger y Nightmare), trucos, velocidad
  con L2, guardar en cualquier sitio, configurar teclado y guardar partida.
- Las opciones que se pueden aplicar al vuelo se aplican al momento; si un cambio necesita reiniciar, el juego **lo
  guarda y se reinicia solo**.

### 🎮 Controles modernos
- **Stick izquierdo: controles modernos.** Aya anda hacia donde empujas, respecto a la cámara, como en el remake
  de *Resident Evil*. Los giros son instantáneos, con el stick a tope corre y, cuando la cámara cambia de plano, se
  mantiene la dirección hasta que muevas el stick, así que nunca se da la vuelta en un cambio de escena.
- **Cruceta: controles clásicos de tanque**, intactos. Los dos funcionan a la vez, sin nada que configurar.
- **También en combate**: con el arma lista, el stick mueve a Aya al instante; al soltarlo, el autoapuntado del
  propio juego la vuelve a girar hacia el objetivo fijado, lista para disparar.
- **Tu mando, tus botones**: el juego sigue al último mando que uses, y los menús muestran sus iconos por posición
  física: **PlayStation, Xbox, Nintendo Switch, Steam Deck o teclado**, en HD.
- **Configurar teclado** dentro del juego, con un **esquema moderno** (WASD para moverse respecto a la cámara, clic
  derecho para apuntar, clic izquierdo para disparar).

### ⚡ Velocidad y trucos
Inspirados en los potenciadores que Square Enix añadió a las reediciones modernas de clásicos como
**FINAL FANTASY VII**. Cada uno activo queda en pantalla como un icono en la esquina superior derecha.

<table>
  <tr>
    <td align="center" width="33%"><img src="media/icons/speed_x4.png" alt="Velocidad" width="80"><br><b>Velocidad x2, x4 u x8</b><br>Mantén <b>L2</b> (la velocidad se elige en Option → Extras)</td>
    <td align="center" width="33%"><img src="media/icons/hp_infinite.png" alt="PV infinitos" width="80"><br><b>PV infinitos</b><br><b>L3 + ✕</b></td>
    <td align="center" width="33%"><img src="media/icons/mp_infinite.png" alt="PM infinitos" width="80"><br><b>PM infinitos</b><br><b>L3 + □</b></td>
  </tr>
</table>

Los trucos están apagados hasta que pongas **Trucos** en Sí, en Option → Extras. Después, **L3 + △** mantiene los BP
al máximo y **L3 + ○** mantiene la EXP en 6000 para mejorar a Aya; los mismos botones otra vez quitan el truco.

### 💾 Guardado y disco único
- **Guardar en cualquier sitio**: **L1 + R1 + START** (o la fila **GUARDAR** del menú de START) abre la pantalla de
  guardado del propio juego estés donde estés, fuera de combates, escenas y salas de jefe, y la partida te devuelve a
  ese mismo punto. Se puede desactivar en Option → Extras.
- **99 ranuras de guardado** en vez de tarjetas de memoria, de 15 en 15 (L2 / R2 para cambiar de página). Además, el
  guardado es más seguro: si el juego se cierra a mitad de guardar, la partida anterior queda intacta, y se guarda una
  copia de seguridad.
- **Un solo disco**: los dos discos se juegan como un único juego. Cuando la historia pasa al disco 2, o continúas una
  partida del disco 2, la pantalla de cambio de disco no aparece.
- **Salir** en el menú de pausa te devuelve al menú principal, y la pantalla de título tiene la opción **Salir del
  juego**.

### 🌍 Un solo juego, seis idiomas
- **Inglés, castellano, francés, alemán, italiano y japonés**, todos en el mismo juego, elegidos en Option → Gráficos.
- Cada idioma usa el **texto oficial de su propia edición de PlayStation**: diálogos, fichas de objetos y armas,
  mensajes de la tarjeta de memoria y etiquetas de los menús. Las pocas etiquetas que las localizaciones originales
  dejaron en inglés también se han traducido, incluidas las de las fichas de armas (RATE, RANGE…) y los nombres de las
  Energías Parásitas.
- **Pantalla de título traducida** y la misma pantalla de editora en todos los idiomas.
- **En camino**: el contenido propio de la edición japonesa (dibujos de objetos, mapas y voces) desde tus propios
  discos japoneses, y la música japonesa.

### 🎨 Remasterización HD
- **Fondos prerrenderizados en HD** a 1440×1080, incluidos los que se cargan por tiras durante las escenas del juego
  y las partes animadas de algunos fondos (escaleras mecánicas, la fuente, carteles).
- **Modelos 3D en HD** de Aya, los personajes y los enemigos, con sus texturas HD.
- **Los cuadros de texto, las transiciones de puertas, las sacudidas de pantalla y el destello de entrada al combate se
  mantienen en HD.** El juego original congelaba la pantalla a 320×240 en todos esos casos; la remasterización
  conserva la resolución completa.
- **Capas de primer plano en HD** que casan con los fondos HD, con los bordes limpios.
- **Texto legible en los fondos**: carteles, pósteres y rótulos que el reescalado había emborronado o inventado se han
  rehecho para que se lean como en el original.
- **Texturas remasterizadas** de personajes, enemigos, armas, HUD, menús y los 121 objetos del inventario.
- **Texto en HD en los seis idiomas**: diálogos, carteles de nombre y menús se escriben en alta resolución mientras el
  juego los dibuja, con la disposición y los colores del propio juego (blanco, verde de selección, texto rojo y azul).
- **Fuente de los menús en HD** y **marcos de menú al píxel** a cualquier resolución.
- **Cinemáticas en alta resolución**: cada fotograma de los FMV se sustituye por su versión en alta resolución
  mientras el juego lo decodifica, así que los vídeos conservan el audio y el ritmo del propio juego y nunca se
  desincronizan. Los vídeos originales siguen disponibles desde las opciones.

---

## Hoja de ruta

| Estado | Característica |
|:---:|---|
| ✅ | **Beta pública** para Windows y Linux / Steam Deck (0.1.0 y 0.1.1) |
| ✅ | **PE2Launcher**: instala desde tus propios discos (comprobados con los originales), descarga el pack HD cifrado y ligado a tus discos, actualiza |
| ✅ | Un único motor para los seis idiomas |
| ✅ | **Renderizador Vulkan**, renderizado a alta resolución (escala 3D hasta x12, salida hasta 5K) y precisión de geometría |
| ✅ | Buffer de profundidad y tapado de grietas (modelos sin parpadeos) |
| ✅ | Opciones del Remaster dentro del menú Option del juego, con modos Original y HD |
| ✅ | **60 FPS** por interpolación de polígonos (experimental) |
| ✅ | **Panorámico 16:9** (opcional), con los menús en 4:3 y el HUD en las esquinas o en 4:3 |
| ✅ | **Controles modernos** en el stick junto a los clásicos en la cruceta |
| ✅ | Botones de PlayStation, Xbox, Switch, Steam Deck y teclado; configurar teclado dentro del juego |
| ✅ | **Guardar en cualquier sitio** y 99 ranuras de guardado |
| ✅ | **Un solo disco** (sin pantalla de cambio de disco) y cargas rápidas |
| ✅ | Velocidad con L2 (x2, x4, x8) y trucos (PV y PM infinitos, BP y EXP al máximo) |
| ✅ | Barra de vida de los enemigos y contador de FPS |
| ✅ | **Seis idiomas**: inglés, castellano, francés, alemán, italiano y japonés |
| ✅ | Fondos HD, texturas HD, modelos HD y cinemáticas HD |
| ✅ | Texto en HD en los seis idiomas |
| ✅ | Avisar de fallos desde el juego (F8) |
| 🚧 | Más salas a 60 FPS (algunas siguen a 30 FPS) |
| 🚧 | Pulir el pack HD: texturas pendientes, los ojos de los Golems y algunos modelos provisionales |
| 🔜 | Contenido japonés desde tus propios discos japoneses (dibujos de objetos, mapas, voces) y música japonesa |
| 🔜 | Versión de macOS de la 0.1.1 (la 0.1.0 tuvo una experimental) |

---

## Novedades

**20-12-2026 — Beta 0.1.1: más fluida, más HD y muchos arreglos**
- **Más fluida**: en los combates más pesados con modelos HD, cada fotograma baja de unos 19 ms a unos 13 ms. Las
  salas a 30 FPS (la plaza de Akropolis) ya no dan tirones, y las salas con un recorte en primer plano (por ejemplo,
  un pasillo del refugio) ya van a 60 FPS.
- **Se acaba el cierre al arrancar en NVIDIA antiguas** (GTX 700, 900 y 1000).
- **Contador de FPS** (arriba a la izquierda; se quita en Option → Gráficos) y un mensaje claro si el PC no tiene
  Vulkan 1.1.
- **Mandos**: el juego usa el último mando que toques, y el teclado se configura desde el propio juego.
- **Steam Deck / Linux**: el lanzador recuerda dónde instalaste el juego, ya no se mezclan idiomas y cerrar el juego
  es instantáneo.
- **Más HD**: los 121 objetos del inventario rehechos, fondos que faltaban, piezas de Akropolis que ya no bajan a baja
  resolución, monstruos con su textura correcta, fondo HD tras la escena de la máquina del refugio, puerta del puente
  de Akropolis en HD, ojos redondos del Stranger y del Brain Stinger, y la cara de Kyle sin el corte.
- **Guardar en cualquier sitio**: ya no deja guardar en salas de jefe, las partidas rotas se arreglan solas y se puede
  desactivar.
- **Arreglos**: Resplandor (Flare), brillo del puente de Neo Ark, texto del epílogo del final bueno, traducciones,
  botones que siguen a tu mando, nombres BRUTE / MOSSBACK y menú de combate en japonés.
- **Windows y Linux / Steam Deck**; la versión de macOS de la 0.1.1 llegará más adelante.

**17-12-2026 — Primera beta pública (0.1.0)**
- **PE2Launcher** instala el juego desde tus propios discos USA y descarga el pack HD, cifrado y ligado a tus discos.
- Windows y Linux / Steam Deck, más una versión experimental de macOS.
- Fondos, texturas, FMV y modelos 3D en HD; texto en HD; panorámico y 60 FPS; cargas rápidas, guardar en cualquier
  sitio y controles modernos; opciones del Remaster dentro del menú Option del juego; velocidad con L2; **F8** para
  avisar de un fallo.

**15-11-2026 — Más fluido con programas de directo, caras en HD y una tanda de arreglos de los directos**
- **Rendimiento más fluido**, también al emitir o grabar: el renderizador Vulkan ya no espera a la gráfica en cada
  fotograma, el control del ritmo ya no ocupa un núcleo del procesador, las texturas HD se descomprimen en segundo
  plano, las pasadas de dibujo se comparten entre lotes y más código del juego se ejecuta de forma nativa en vez de
  interpretado. Los vídeos a pantalla completa ya no copian cada fotograma dos veces y el audio tiene más margen.
- **Cinemáticas HD**: se acabó el parpadeo adelante y atrás en los tramos con fotogramas repetidos y, en panorámico,
  los vídeos también llenan la pantalla 16:9.
- **Caras en HD**: Aya y Kyle conservan la cara HD durante y después de los diálogos, y el parpadeo de Aya tiene sus
  propios fotogramas HD. La textura entera de Kyle (cara, brazos y ropa) ya está en HD.
- **Modelos**: los ojos brillantes de los monstruos ya no se cortan ni parpadean, y desaparecen los pinchos negros que
  salían en los monstruos al transformarse o al aparecer y desaparecer con un fundido.
- **Panorámico**: el mapa (SELECT) se queda en 4:3 como el menú de pausa, la barra de vida del compañero (Kyle) se
  queda en su esquina 4:3 y el texto de las pantallas de carga ya no sale partido.
- **Pack HD**: las texturas HD aparecen al momento al entrar en una sala, cerrar el mapa ya no deja piezas en SD, los
  monitores de vigilancia conservan su gris original, más carteles con el nombre de quien habla están en HD, y se han
  añadido o rehecho varios fondos y texturas.
- Los atajos de los potenciadores (SELECT + botones) también funcionan cuando la ventana del juego no tiene el foco.
- **Guardar en cualquier sitio** quedó probado y confirmado en directo.

**15-10-2026 — Vulkan, DLSS y FSR, un menú del Remaster nuevo y botones según el mando**
- **Renderizador Vulkan**, ahora el de por defecto, con todas las mejoras del proyecto: pack HD, panorámico, 60 FPS,
  texto y vídeos en HD. Además carga menos el procesador que el de OpenGL.
- **DLSS 4 / DLAA de NVIDIA y FSR 3.1 de AMD**: antialiasing temporal a la escala 3D, o reconstrucción desde una
  resolución menor en los modos Calidad, Equilibrado, Rendimiento y Ultra. El emparejado de polígonos de los 60 FPS da
  ahora también **vectores de movimiento** reales, así que los personajes en movimiento ya no dejan estela.
- **Menú del Remaster nuevo** en tres pestañas (Gráficos, Mejoras, Extras), con 15 resoluciones hasta 5K, incluidas
  Steam Deck y ultrapanorámicas, una barra de escala 3D hasta x12 que propone el valor adecuado para cada modo, y la
  elección del reescalador.
- **Buffer de profundidad y tapado de grietas**: los modelos ya no parpadean ni muestran costuras a alta
  resolución.
- **Botones según el mando**: los menús muestran los botones del mando que estás usando (PlayStation, Xbox, Switch,
  Steam Deck o teclado), en HD, y el teclado se puede configurar desde el menú.
- **Guardar en cualquier sitio**: pulsa **L1 + R1 + START** (o usa la pestaña Extras) y el juego abre su propia
  pantalla de guardado, como si estuvieras en un teléfono; al cargar esa partida, Aya aparece justo donde guardaste.
- **Todos los modos de juego desbloqueados** desde la pestaña Extras, sin tener que terminar antes el juego.
- **Salir** en el menú de pausa vuelve ahora al menú principal, y desde la pantalla de título se puede cerrar el juego.
- **Panorámico**: la pantalla de título se queda en 4:3 y la demo ocupa toda la pantalla con su logotipo en la esquina.
- **Controles modernos**: mantener el stick a través de varios cambios de cámara ya no hace que Aya vaya y vuelva.
- **Pack HD**: texto legible en carteles y pósteres, piezas de primer plano dibujadas directamente con el fondo HD,
  fuente de menús en HD, marcos de menú al píxel y personajes que conservan sus texturas HD después de vídeos, efectos
  y estados guardados.
- La **pantalla completa** ya no se va a negro al hacer clic: el juego le pide al controlador que no pase al modo
  exclusivo.
- En pruebas: una versión para **Linux / Steam Deck** que ya funciona.

**17-09-2026 — Panorámico, texto HD en todos los idiomas y un solo lanzador**
- **Panorámico 16:9**, como opción del menú del Remaster. La escena 4:3 se amplía hasta llenar la pantalla y cada
  cámara tiene su propio encuadre, para que los personajes no pierdan la cabeza ni los pies. El HUD, los cuadros de
  texto, el menú de pausa, la pantalla de examinar objetos y los efectos se quedan en su sitio y tamaño 4:3, y el
  modo a 60 FPS sigue funcionando. Con la opción desactivada, el juego se ve exactamente como antes.
- **Letras HD terminadas** en castellano, francés, alemán e italiano, y ahora también en **japonés**: cada carácter
  de los diálogos se identificó leyendo cada frase en su contexto y se comprobó después con la forma de la letra
  original. Las que no se pudieron confirmar conservan un reescalado limpio en vez de arriesgar un kanji equivocado.
  Los carteles de nombre japoneses y la fuente de menús, tienda y objetos también están en HD.
- **"Now Loading" más rápido**: esas pantallas duran ahora unos 3 segundos en vez de 8.
- **Traducciones completadas**: etiquetas de las fichas de armas (RATE, RANGE…), nombres de las Energías Parásitas
  y algunas etiquetas de menú que seguían en inglés, abreviadas donde el hueco original es pequeño. La ayuda de Salir
  indica ahora que cierra el juego.
- **Un solo lanzador**: solo hay que abrir `pe2.exe`; el idioma elegido decide qué motor se ejecuta, y el motor
  japonés vive ahora en su propia carpeta `engine`.
- **Texturas HD por idioma**: el pack puede guardar una versión de cualquier imagen para cada idioma, que se usa para
  la pantalla de título traducida, y todas las regiones muestran ya la misma pantalla de editora antes de la intro.

**16-09-2026 — Letras de los diálogos en HD**
- Las letras de los cuadros de diálogo y los carteles con el nombre de quien habla se dibujan ahora en **alta
  resolución**. Cada sala trae su propio atlas de letras; el Remaster reconoce cada letra mientras el juego la
  dibuja y la sustituye por una versión nítida trazada con la tipografía **CMU Sans Serif**, ajustada al tamaño y
  la posición exactos de la original para que el texto no se descoloque. Las paletas del juego se aplican en
  directo, así que el texto blanco, verde, rojo y azul y los carteles de nombre mantienen sus colores.
- Cada idioma tiene su propio juego de letras, con sus acentos y signos (¡ ¿ ñ é ß ä ö ü « » …), y solo se usa
  el del idioma con el que juegas.
- El inglés está terminado; castellano, francés, alemán e italiano están generados y en pruebas. Después, el
  japonés.

**16-09-2026 — Controles modernos, motor japonés y nuevo menú del Remaster**
- **Controles modernos**: el stick izquierdo mueve a Aya respecto a la cámara, como en el remake de *Resident
  Evil*, con giros instantáneos y carrera con el stick a tope; en un cambio de plano se mantiene la dirección hasta
  que muevas el stick. La cruceta conserva los controles clásicos de tanque y los dos funcionan a la vez. También
  en combate: el stick mueve a Aya con el arma lista y, al soltarlo, el autoapuntado del juego la devuelve al
  objetivo. Los fundidos de animación al empezar a andar, correr o bajar el arma se han acortado para que responda
  al momento.
- **Motor japonés**: la edición japonesa funciona ya como un segundo motor con sus menús, fichas y diálogos nativos
  y todas las mejoras del proyecto (pack HD, cinemáticas, 60 FPS, disco único, potenciadores). Al elegir japonés en
  el menú de opciones se cambia de motor automáticamente; los dos comparten carpeta y tarjeta de memoria.
- **Menú del Remaster rehecho**: el idioma en primer lugar y traducido al vuelo mientras lo eliges, tipografía nueva
  generada desde las fuentes Teko, Rajdhani, Barlow y Noto Sans JP, botones de PlayStation, marcos limpios y sonidos
  al abrir, moverse, elegir y guardar. El menú de estados guardados y los mensajes en pantalla siguen el idioma
  elegido.

**16-09-2026 — Seis idiomas en un solo juego**
- El proyecto pasa a tener como base la **edición americana**, y sobre ella se importan los demás idiomas:
  **castellano, francés, alemán, italiano** y **japonés**, elegidos desde el menú de opciones del Remaster.
- Cada idioma trae el **texto oficial de su propia edición de PlayStation**: los diálogos, con la tipografía de cada
  idioma, las fichas de objetos y armas, los mensajes de la tarjeta de memoria y las etiquetas de los menús. Donde las
  localizaciones originales dejaron etiquetas en inglés, también se han traducido. Unas pocas salas cuya lógica de
  diálogos cambia entre regiones usan la lógica americana con el texto localizado, así que no queda nada sin traducir.
- Los **diálogos japoneses** no cabían en el disco americano (la tipografía de kanji ocupa dos o tres veces más), así
  que las imágenes de letras se entregan directamente a la memoria de vídeo mientras el juego carga cada sala. Los menús
  y fichas japoneses usan otro motor de texto; ha empezado una versión dedicada sobre el ejecutable japonés.
- Por dentro: el motor de traducción recorre cada módulo cargado una sola vez en vez de una por texto, lo que elimina
  los tirones en las pantallas de carga; y cargar una partida con un idioma traducido, que se quedaba en "Now loading",
  está arreglado.

**15-09-2026 — Menú de opciones del Remaster, potenciadores, estados guardados y un solo disco**
- **Menú de opciones del Remaster** dentro del juego, desde Opciones en el menú principal y con el estilo del propio
  juego: modo Original o HD, resolución hasta 4K, texturas y vídeos HD, FXAA, scanlines, 60 FPS y opciones de ventana.
  El juego se reinicia solo para aplicar los cambios que lo necesitan.
- **Potenciadores** inspirados en las reediciones de Square Enix como FINAL FANTASY VII: mantén L2 para jugar a
  velocidad x4 y activa HP infinita, MP infinita, BP y EXP al máximo con SELECT y los botones de acción. Los
  potenciadores activos se muestran como iconos.
- **Menú de estados guardados** rediseñado con el aspecto del juego: 12 ranuras con miniatura y fecha.
- **Un solo disco**: el runtime cambia de disco por su cuenta antes de que el juego lo pida, así que la pantalla de
  cambio de disco desaparece, también al continuar una partida del disco 2 o al cargar un estado guardado.
- **Cinemáticas en alta resolución**: los FMV se sustituyen fotograma a fotograma por su versión en alta resolución
  mientras el juego sigue reproduciendo su propio audio, así que van perfectamente sincronizados.
- **HD en todas partes**: antialiasing FXAA, el destello en blanco y negro al empezar el combate y las sacudidas de
  pantalla de los jefes conservan la resolución completa, y las cinemáticas siguen sincronizadas con las cargas rápidas
  de puertas y cámaras.

**14-09-2026 — 60 FPS, recorte preciso, menús en castellano y herramientas**
- **Juego a 60 FPS** (experimental). Forzar el juego a 60 lo ponía al doble de velocidad, así que el renderizador graba
  todos los polígonos de cada fotograma y compone uno intermedio con la geometría 3D a medio camino entre dos
  fotogramas. Empareja los polígonos por sus coordenadas de textura, deja quietos el texto y el UI, y se desactiva solo
  en cambios de cámara, cargas, pantallas congeladas y vídeos. Sin retraso añadido en los mandos.
- **Recorte preciso**: los personajes lejanos perdían triángulos porque la PlayStation decide la visibilidad con
  coordenadas enteras. El GTE conserva ahora la precisión subpíxel a través de las recargas de vértices del propio
  juego, y cada decisión de recorte se toma con ella.
- **Menús y fichas en castellano**: las últimas cadenas en inglés (etiquetas de menú, fichas de munición y
  protecciones) se traducen en memoria y al vuelo cuando se leen del disco, sin tocar los ficheros del juego.
- **Para quien hace texturas**: el pack HD se divide ahora en *final*, *en proceso* y *faltantes*, los ficheros usan
  los nombres del disco y el juego recarga cualquier PNG en cuanto se guarda.

---


## Preguntas frecuentes

**¿Se puede descargar?**
Sí, como beta pública para Windows y Linux / Steam Deck: descárgala en
[Releases](https://github.com/faligame/Parasite-Eve-2-HD-Remaster/releases/latest) y abre `PE2Launcher`. La versión de
macOS de la 0.1.1 todavía no está disponible. Sigue siendo una beta: guarda a menudo y en ranuras distintas.

**¿Necesito el juego original?**
Sí. Necesitas tus propios discos originales de *Parasite Eve II* (versión USA, los dos discos) en imagen .cue/.bin. El
lanzador los comprueba y construye el juego a partir de ellos; nunca se distribuyen datos del juego.

**¿Qué necesito para jugar?**
Windows o Linux de 64 bits (SteamOS incluido) y una tarjeta gráfica con Vulkan 1.1.

**¿Cómo aviso de un fallo?**
Pulsa **F8** (o **L1 + R1 + SELECT**) en el juego, o abre un
[issue](https://github.com/faligame/Parasite-Eve-2-HD-Remaster/issues/new/choose).

**¿Es un emulador?**
No. Es una versión nativa de PC del juego.

**¿Está disponible el código fuente?**
Por ahora no.

---

## Créditos

Este proyecto se apoya en estos proyectos y personas increíbles:

| Proyecto | Autor | Para qué se usa | Licencia |
|---|---|---|---|
| [PSXRecomp](https://github.com/mstan/psxrecomp) | Matthew Stan | El recompilador estático de PlayStation y el runtime fiel al hardware sobre el que se construye esta versión | PolyForm Noncommercial 1.0.0 |
| [Descompilación de Parasite Eve II](https://github.com/GabeRealB/parasite-eve-2-decomp) | GabeRealB y colaboradores | Formatos de archivo del juego, herramientas de extracción, símbolos y nombres de salas | CC0 1.0 |
| [DuckStation](https://github.com/stenzek/duckstation) | Stenzek | Referencia para los nombres de reemplazo de texturas y la decodificación MDEC, para que los packs de DuckStation funcionen tal cual | CC BY-NC-ND 4.0 |
| [Beetle PSX](https://github.com/libretro/beetle-psx-libretro) | libretro, basado en Mednafen | Referencia de precisión usada por PSXRecomp | GPL-2.0 |
| PGXP | iCatButler | Técnica original de precisión de geometría | — |
| FXAA | Timothy Lottes (NVIDIA) | Técnica original de antialiasing aproximado rápido | — |
| [Free Controller & Key Prompts](https://thoseawesomeguys.com/prompts/) | Xelu | Iconos de botones de cada mando y del teclado | CC0 1.0 |
| [PlayStation Specifications (psx-spx)](https://psx-spx.consoledev.net/) | Martin "nocash" Korth y colaboradores | Documentación del hardware y de los contenedores de archivos | — |
| [Teko](https://github.com/googlefonts/teko), [Rajdhani](https://github.com/itfoundry/rajdhani), [Barlow](https://github.com/jpt/barlow), [Noto Sans JP](https://github.com/notofonts/noto-cjk) | Indian Type Foundry, Jeremy Tribby, Google y Adobe | Tipografía de los menús del Remaster | SIL OFL 1.1 |
| [Rubik](https://github.com/googlefonts/rubik), [Saira](https://github.com/Omnibus-Type/Saira), [Zen Kaku Gothic New](https://github.com/googlefonts/zen-kakugothic) | Autores de los proyectos Rubik, Saira y Zen Kaku Gothic | Texto HD de diálogos y menús | SIL OFL 1.1 |
| [CMU Sans Serif](https://cm-unicode.sourceforge.io/) | Donald Knuth (Computer Modern), Andrey V. Panov (CM-Unicode) | Primeras letras HD de los diálogos | SIL OFL 1.1 |
| Herramienta de sustitución de fuentes | u/Over_Transition_8907 | Idea original de las letras HD y referencia de glifos para identificar las letras del juego | — |
| [Icono del juego](https://www.steamgriddb.com/) | Ghoulrx (SteamGridDB) | Icono del ejecutable del juego | — |

Librerías: [Vulkan](https://www.vulkan.org) (Khronos), [SDL3](https://libsdl.org), [xxHash](https://github.com/Cyan4973/xxHash) (Yann Collet),
[stb_image](https://github.com/nothings/stb) (Sean Barrett), [libchdr](https://github.com/rtissera/libchdr) y [zlib](https://zlib.net).

Pack HD Remaster y proyecto: **faligame**.

---

## Aviso legal

Este es un proyecto fan sin ánimo de lucro y no está afiliado, respaldado ni patrocinado por Square Enix.
*Parasite Eve*, *Parasite Eve II* y *FINAL FANTASY VII* son marcas registradas de Square Enix Co., Ltd. Todo el contenido del juego pertenece a sus respectivos propietarios.
PlayStation, Xbox, Nintendo Switch y Steam Deck son marcas de sus respectivos propietarios.
Este repositorio no contiene ni distribuirá nunca archivos del juego, BIOS ni recursos del juego protegidos por derechos de autor.
