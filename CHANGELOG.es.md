# 📝 Historial de versiones

[← Volver al inicio](README.es.md) · [English](CHANGELOG.md) · [Português](CHANGELOG.pt.md) · **Español**

Todo lo que cambió en el **menú** (`BOOT.ISO`), en el **firmware NGCD** (loader + MCU) y en las **herramientas** (página web y `generate_usb.py`), de la versión más nueva a la más antigua.

- [Menú 1.3.2](#-menú-boot---132)
- [Menú 1.3.1](#-menú-boot---131)
- [Menú 1.3](#-menú-boot---13)
- [Menú 1.2](#-menú-boot---12)
- [Menú — 1.1](#-menú--11)
- [Menú — 1.0](#-menú--10)
- [Menú — antes de la 1.0 (versiones 0.x)](#-menú--antes-de-la-10-versiones-0x)
- [Firmware NGCD](#-firmware-ngcd)
- [Herramientas (página, generate_usb.py)](#-herramientas-página-generate_usbpy)

---

## 🚀 Menú (BOOT) - 1.3.2

*Filtro por tipo de juego. El firmware es el mismo de la 1.3.*

- **Filtro por tipo**: en el filtro (SELECT), la columna de la derecha ganó **TIPO**, con Oficial, Conversión, Homebrew y Port (y Demo, Hack y Prototipo, si hay). Se puede marcar más de uno. Solo aparece cuando la tarjeta tiene juegos de más de un tipo.
- **De dónde viene el tipo**: del gamelist (`Type=`). Si el juego no está en el gamelist, de la etiqueta en el nombre de la carpeta, como (Homebrew), (Port) o (Conversion). Sin ninguno de los dos, cuenta como Oficial.
- **Acerca de**: muestra Menú 1.3.2.

### 🌐 Página y generate_usb.py
- **Tipo de cada juego**: la página y generate_usb.py graban el tipo en la lista de la tarjeta. Graba la tarjeta otra vez para que el filtro por tipo use el gamelist.
- **Gamelist**: tipo de los 159 juegos (114 Oficial, 26 Conversión, 12 Homebrew, 7 Port), texto nuevo de The King of Dragons (port de Teo Tormo) y la región que faltaba en 8 juegos.

### 🧩 Firmware
- **Sin cambios**: loader NGCD 14, MCU NGCD 00.15, CPLD 00.03 (los mismos de la 1.3).

---

## 🚀 Menú (BOOT) - 1.3.1

*Correcciones del menú, la página y generate_usb.py. El firmware es el mismo de la 1.3.*

- **Portadas: cambio de página**: la página anterior ya no aparece con los colores cambiados, y el cambio ya no tiene ruido. Las portadas cambian de 2 en 2.
- **Portadas: Favoritos**: al quitar un juego de Favoritos, las páginas siguientes ya no muestran portadas de la lista antigua.
- **Menú en español o inglés**: un vídeo de vista previa grande podía borrar los textos del idioma. Corregido.
- **Acerca de**: muestra Menú 1.3.1.

### 🌐 Página y generate_usb.py
- **Todo en .ngcd**: el menú va siempre a .ngcd/boot (antes la página podía crear la carpeta .boot en la raíz). Las carpetas antiguas de la raíz (.boot, .config, .media, .wad, .roms, _BOOT) pasan a .ngcd al grabar. Las opciones van siempre a .ngcd/config. En la raíz quedan solo los juegos y el .WAD.
- **generate_usb.py**: las listas missing_*.txt quedan en .ngcd cuando la carpeta de medios es la propia tarjeta.
- **Textos de juegos nuevos**: Cadillacs and Dinosaurs, Final Fight y Street Fighter II Champion Edition (ports de Teo Tormo).
- **Aviso del firmware**: instala el firmware NGCD solo con el SD Loader ya en el firmware oficial 0.11 (MCU 00.11, CPLD 00.03).

### 🧩 Firmware
- **Sin cambios**: loader NGCD 14, MCU NGCD 00.15, CPLD 00.03 (los mismos de la 1.3).

---

## 🚀 Menú (BOOT) - 1.3

*Los cambios del propio menú (el `BOOT.ISO`). El loader y el MCU nuevos están en [Firmware](#-firmware-ngcd).*

- **Carpeta única .ngcd**: todo lo del menú queda en una sola carpeta en la tarjeta (.ngcd): menú, opciones, portadas, partidas, DIPs, BIOS y WADs. Al encender, el menú mueve solo las carpetas antiguas. En la raíz quedan solo los juegos.
- **Partidas en la tarjeta en .ngcd/saves**: el gestor de almacenamiento y la copia de la memoria graban allí. Los .SAV de la raíz se mueven solos.
- **Asistente de configuración**: la primera vez (y una vez para quien actualiza) elige idioma, vista de juegos, música, efectos y fondo. También en Opciones > General.
- **Prueba del dispositivo en lenguaje sencillo**: una línea por tema en verde, amarillo o rojo, y qué hacer. C muestra los detalles.
- **Prueba del mando con los 2 mandos**: números 1 y 2 debajo del mando: el 1 se enciende en blanco, el 2 en negro.
- **Aviso de tarjeta casi llena**: con menos de 100 MB libres, al encender y en la Prueba del dispositivo.
- **Información del SD Loader**: muestra la versión del menú y el espacio de la tarjeta en una línea (libre / total).
- **Acerca de**: muestra Menú 1.3.

### ⚡ Mejoras
- **Guardado seguro**: opciones, favoritos, recientes y estadísticas se graban en un archivo temporal y se cambian solo al final. Si se corta la luz en medio, el archivo antiguo sigue (necesita el MCU 00.15).
- **Todo en texto**: los botones de abajo, las ventanas y los nombres de la pantalla principal dejaron de ser imagen. Las traducciones van en un archivo aparte, lo que prepara otros idiomas.
- **Página y generate_usb.py**: graban todo en .ngcd y mueven allí las carpetas antiguas de la tarjeta.

### 🐛 Fallos corregidos
- **Lista guardada en tarjeta casi llena**: no se grababa (quedaba el ngcdgames.tmp) y el menú se trababa un momento. Ahora el menú espera a que el SD Loader termine.
- **Portada, pantalla o vídeo que falta en la tarjeta**: el menú se colgaba cuando la lista decía que el archivo existía y no estaba en la tarjeta.
- **Espacio libre por debajo de 1 GB**: se redondeaba mal (204 MB como 0.1 GB). Ahora se muestra en MB.

---

## 🚀 Menú (BOOT) - 1.2

*Los cambios del propio menú (el `BOOT.ISO`). El MCU nuevo está en [Firmware](#-firmware-ngcd).*

- **Portada por defecto nueva**: el juego sin portada muestra un panel oscuro con una línea dorada y el nombre o la sigla del juego (AOF3, KOF98), centrado, en todas las vistas. Se quita el CD sobre fondo blanco.
- **Salto por letra**: Arriba/Abajo van a la letra anterior/siguiente en Carrusel, Carrusel FX, Vitrina y Franja; en la Lista, Izquierda vuelve una letra.
- **Vitrina y Franja**: la descripción se desplaza sola cuando no cabe (espera unos 3 segundos).
- **Acerca de**: muestra Menú 1.2.

### ⚡ Mejoras
- **Portadas**: avanzar y volver de página al instante (la página anterior y la siguiente ya quedan listas).
- **Carrusel y Carrusel FX**: la portada del centro y la vecina se preparan antes; cambian al instante al moverte.
- **Guardado más rápido**: graba solo el archivo que cambió (opciones, favoritos o estadísticas), no los cuatro siempre.
- **Volver con B**: sale de la lista al instante; la grabación ocurre ya en la pantalla principal.
- **Opciones**: se cierran directo al menú principal.
- **Carrusel FX**: sin el espejo debajo de la portada.

### 🐛 Fallos corregidos
- **Reinicio o pantalla de error al abrir las Opciones**: después de usar la vista Portadas.
- **Miniatura del Último juego**: con un trozo de otra portada debajo.
- **Portadas**: la tercera página salía desordenada.
- **Carrusel**: borde rojo cortado a la derecha y rectángulo negro detrás de la portada del centro.
- **Carrusel FX**: el nombre del juego quedaba en pantalla un instante al deslizar.
- **WAD de actualización**: una vez instalado, sale solo de la raíz a la carpeta .wad (la consola ya no parpadea en verde en cada encendido).
- **LED**: los colores estaban cambiados.

---

## 🚀 Menú (BOOT) — 1.1

*Los cambios del propio menú (el `BOOT.ISO`). El menú dentro del juego (Cheats y DIPs) es del **loader** — mira [Firmware](#-firmware-ngcd).*

- 🔄 **"Leer de nuevo la SD" con barra de progreso, como el 3DO.** Abre una ventana con la barra mientras lee los juegos y termina con la lista guardada y el total.
- 🗂️ **Lista de juegos guardada.** El menú guarda la lista leída de la tarjeta (`.config/ngcdgames.ode`) y la próxima vez carga rápido. **Leer al encender**: Sí, Solo si hay nuevos, o No.
- 🧪 **Prueba del Dispositivo, como el 3DO.** Comprueba las versiones, la tarjeta y la lista guardada, y guarda un `ngcddiag.txt` en la tarjeta.
- ⭐ **Favoritos, Recientes y Estadísticas vacíos** muestran un aviso en una ventana, en vez de abrir una lista vacía.
- Conteo en singular (**"1 juego"** en vez de "1 juegos"); pantalla de carga sin la lluvia.
- **Acerca de** muestra **Menú 1.1**.

### 🐛 Fallos corregidos
- **Lista guardada en 0 bytes.** Si "Leer de nuevo la SD" se interrumpía a la mitad (mando sin pila, corte de luz, error de la tarjeta), `ngcdgames.ode` quedaba vacío y el menú se trababa en el siguiente arranque. Ahora la lista se escribe en un archivo temporal y solo reemplaza a la definitiva cuando está completa; una lista vacía o dañada se borra y se rehace sola.

### 🌐 Página (index.html)
- La cabecera muestra las versiones nuevas: **menú 1.1** y **loader NGCD 13** ("En la tarjeta" también reconoce el loader 13).
- Las **Novedades** de la página traen la lista de la 1.1 en los 3 idiomas.

---

## 🚀 Menú — 1.0

Primera versión pública. Reúne todo lo hecho en las versiones de desarrollo (0.x), descritas abajo, y añade:

- 📊 **Barras de la SD y de la NVRAM rediseñadas.** El nombre en la letra del menú con sombra, el carril oscuro con lo usado en color (azul en la SD, amarillo en la NVRAM) y el espacio libre alineado a la derecha, con las letras más juntas.
- 🌙 **Protector de pantalla como en 3DO**: nuestro logo y cada consola, **uno a la vez**, paseando por la pantalla oscura; cada 2 choques con el borde cambia de imagen. Los textos y las barras del menú ya no aparecen encima.
- 📜 **El nombre largo se desplaza hasta el final**: con el MCU NGCD 00.12 el menú lee el nombre entero de la carpeta (hasta 63 letras; antes paraba en la 25ª) y el título entero del gamelist (antes paraba en la 31ª).
- 💿 **Portada por defecto con las esquinas redondeadas**, como las portadas de verdad.
- 🎞️ **Carrusel FX más fluido**: lee antes las portadas hacia el lado al que avanzas, 2 pasos adelante.
- **Unidad de CD**: se quitó la opción "Iniciar desde el CD" de las Opciones; la caja **CD** del menú principal ya lo hace.
- 🖼️ **Medios en juegos con nombre de carpeta largo**: portadas, pantallas, vídeos y textos aparecen también cuando la carpeta tiene más de 25 letras (como los nombres de Redump). Antes el menú solo encontraba los medios de carpetas de hasta 25 letras. Graba la tarjeta de nuevo con la página o con `generate_usb.py`.
- 🔧 **Ajustes de la prueba en consola**: barras de la SD y de la NVRAM más largas, con los números más espaciados y la unidad (G, M, K) un poco a la derecha; prueba de control con el pie estándar (**MANTÉN Ⓑ PARA SALIR**); información del SD Loader desde arriba, con el número de serie en una línea como los demás; pestaña **CONSOLA** en el gestor de almacenamiento; el protector de pantalla ya no pierde partes mientras el menú cargaba portadas o vídeo.
- **Acerca de** muestra **Menú 1.00**, el firmware del loader, el MCU y el CPLD.

Lo que tiene la 1.0, en resumen: 6 modos de vista (Lista, Portadas, Carrusel, Carrusel FX, Vitrina y Franja), vista previa en vídeo, portadas y pantallas en paquete, favoritos, recientes y estadísticas, filtro por género y país, ficha de cada juego en 3 idiomas, gestor de partidas, caja CD para la unidad de CD, extracción de la BIOS, actualización del firmware desde la consola, 10 músicas, 10 fondos y protector de pantalla.

---

## 🧪 Menú — antes de la 1.0 (versiones 0.x)

Las versiones de desarrollo, de la más nueva a la más antigua.

### 📦 0.70 — Portadas en paquete y Carrusel FX deslizante

**Portadas y pantallas en paquete**
- 📦 **Todas las portadas en un solo archivo** (`.media/covers/cover.pak`, con los 5 tamaños de cada juego) y las pantallas en otro (`.media/screenshots/screenshots.pak`). El menú abre el paquete una vez y va directo a la imagen, en vez de buscar cada archivo en una carpeta con cientos de ellos.
- Imagen fuera del paquete, o tarjeta sin paquete: el menú usa los archivos sueltos.
- En la página, *Medios → Tarjeta*: **Formato de portadas y pantallas: PAK o Individual**. Al cambiar de formato, la página convierte lo que ya está en la tarjeta.

**Carrusel FX**
- 🎞️ **Las portadas se deslizan al moverte**: cada una va de su posición a la de la vecina, girando y cambiando de tamaño.
- **Mucho más rápido**: las multiplicaciones y divisiones del menú pasaron a usar las instrucciones del propio procesador (todo el menú quedó más ligero), cada portada solo cambia de tamaño y posición en cada cuadro, y la portada grande de la vecina ya está en memoria.
- La portada por defecto (juego sin portada) también queda girada hacia el centro, con reflejo.
- Corregidos: una franja de otra portada bajo el reflejo (solo en la consola) y la barra de arriba y el pie cortados a la derecha.

### 📦 0.63 — Correcciones de la prueba en consola
- El Carrusel FX ya no se cuelga al entrar sin las portadas de 96.
- Vitrina y Franja sin los puntitos en la descripción; Franja sin media portada sobre la portada por defecto.
- Botones del pie más juntos, para caber en la TV.

### 📦 0.62 — Carrusel FX, Vitrina y Franja
- 🖼️ **Tres modos de vista nuevos**: **Carrusel FX** (portadas de los lados giradas hacia el centro, en trapecio, con reflejo en el suelo), **Vitrina** (portada grande, ficha y la descripción entera con desplazamiento) y **Franja** (pantalla y datos arriba, fila de portadas abajo).
- **Carrusel con las portadas de dentro más grandes** (96, entre la de fuera y la del centro), en una portada nueva de 16 paletas.
- Pie de Juegos con **C FAV**, **D INFO** y el botón **SELECT FILTRO**; SELECT o START abren el filtro.

### 📦 0.59 a 0.61 — Filtro, extracción de la BIOS y menú en módulos
- 🔎 **Filtro** por género y país, con casillas `[ ]`/`[X]`, cuántos juegos pasan y los botones **A MARCAR**, **B OK**, **C LIMPIAR**.
- 💾 **Extraer ROM**: la consola copia su propia BIOS (512 KB) a `.roms/` (ej. `frontload_japao.bin`), sin duplicar.
- 🧩 **Menú en módulos**: Opciones, partidas, unidad de CD, filtro y los modos nuevos solo se leen al abrirlos. La memoria fija del menú ganó ~68 KB libres.
- Los atajos del loader (A+B+C+D con START/SELECT) ya no sacan del menú sin querer.
- Lista con Vídeo: un juego sin vídeo muestra "Sin vídeo".
- Medidor de tiempo del CD en la banda de información de la lista.
- La carpeta de los firmwares instalados pasó a ser `.wad`.

### 📦 0.52 a 0.58 — Tarjeta con el estándar ODE
- 🗂️ **Todo con el estándar ODE**: el menú en `.boot`, los medios en `.media`, las opciones, favoritos, recientes, estadísticas y la lista de juegos en `.config` (`ngcd*.ode`, texto, una opción por línea), las partidas en `.saves`.
- **Medios fuera del `BOOT.ISO`**: el menú quedó pequeño y las portadas se leen directo de la tarjeta, por el nombre del juego.
- **Vídeo de la lista sin trabas**: leído poco a poco, empieza en cuanto llega el primer cuadro.
- **Portadas guardadas en memoria** y las vecinas leídas con el control quieto.
- **Parte de arriba como en 3DO**: logo en el medio, barras de la SD y de la NVRAM, bandera de la región.
- Opciones nuevas: Barra de la SD, Barra de la NVRAM y Bandera (mostrar/ocultar).
- Carrusel con el marco por fuera de la portada y tamaños escalonados (48, 64, 128).
- El firmware ya instalado no se regraba en cada encendido.

### 📦 0.31 a 0.45 — Caja del juego nueva y Carrusel
- 🎠 **Carrusel**: portada grande de 128 × 128 en el centro y dos a cada lado.
- **Info de los juegos**: sobre la imagen o debajo; pantalla y vídeo en 4:3.
- **Sin rayas al cargar** portada, pantalla y vídeo: los colores solo se graban mientras la TV no dibuja.
- La imagen anterior queda en la caja hasta que la nueva esté lista.
- **Protector de pantalla** con las dos consolas y el logo; bandera de la región arriba.
- Veces jugado en la barra de abajo.
- **Espacio de la tarjeta SD** con el MCU NGCD 00.12.

### 📦 0.21 a 0.30 — Caja CD, partidas y lectura silenciosa
- 💿 **Caja CD** en la pantalla principal, con el disco girando: arranca el CD que está en el lector.
- 💾 **Gestor de almacenamiento**: consola y tarjeta SD, copiar, restaurar y borrar partidas; copia de la memoria entera.
- 🤫 **Lectura silenciosa**: la tarjeta solo se lee mientras la TV no dibuja (sin lluvia en la imagen).
- **Sin parpadeos**: cada pantalla se monta por detrás y aparece entera.
- **Nombre oficial de los juegos** (Título o Carpeta).
- Bandas translúcidas en la portada (transparencia de 0 a 100%), miniatura del último juego, Acerca de y Agradecimientos.

### 📦 0.1 a 0.20 — La base
- **0.20** — Ventana estándar para preguntas, progreso y resultado; unidad de CD, modo desarrollador, Debug DIPs y medidor de tiempo.
- **0.17** — 🎵 10 músicas de fondo, con volumen y Aleatoria; vídeo que empieza más rápido.
- **0.15 y 0.16** — Modo Portadas (rejilla); Opciones en acordeón; Letras para todo el menú.
- **0.10 a 0.14** — 🎬 Vídeo en la lista; portadas con brillo; descripción con márgenes y cambio de juego.
- **0.7 a 0.9** — Sonidos, 9 fondos de pantalla, bandas de año/país y estrella/género; 3 idiomas y los datos de cada juego; 16 disposiciones de la pantalla principal; estrella con efecto al marcar favorito.
- **0.4 a 0.6** — ⭐ Favoritos, recientes y estadísticas; prueba de control, ajuste de imagen, acentos; información de la consola y del SD Loader; portadas y pantallas.
- **0.1 a 0.3** — La primera versión: pantalla principal, lista de juegos y la fuente del estándar ODE; el loader carga el menú solo al encender; opciones y partidas en la tarjeta; región, logo y LED del loader.

---

## 🧩 Firmware NGCD

El firmware viene en un `.WAD` con tres partes: el **loader** (el parche de la BIOS de la consola), el **MCU** (el programa del microcontrolador del SD Loader) y el **CPLD**. Mira la explicación en el [README](README.es.md#-qué-hay-en-el-firmware-wad-loader-mcu-y-cpld).

### NGCD 14 + MCU 00.15 (loader NGCD 14 · MCU NGCD 00.15 · CPLD 00.03)

**🎮 Loader NGCD 14**, lo que cambió:
- Busca el menú en **`.ngcd/boot`** (las tarjetas antiguas siguen funcionando).
- Los DIPs por juego van a **`.ngcd/dips`**.

**⚙️ MCU NGCD 00.15**, lo que cambió:
- Reconoce el menú en `.ngcd/boot`.
- Rehace la lista de juegos después de mover o borrar una carpeta.
- Cambiar un archivo por otro en la misma carpeta es rápido (es lo que usa el guardado seguro del menú).

**🧩 CPLD 00.03**: sin cambio (el original).

Con el firmware antiguo (loader 13 / MCU 00.14) el menú 1.3 funciona: mueve opciones, medios, ROMs, WADs y partidas a `.ngcd`; el menú y los DIPs pasan a `.ngcd` después de actualizar el firmware.

### NGCD 13 + MCU 00.14 (loader NGCD 13 · MCU NGCD 00.14 · CPLD 00.03)

**⚙️ MCU NGCD 00.14**, lo que cambió en esta versión:
- **Abre archivos más rápido**: recuerda la carpeta en uso y no recorre la raíz de la tarjeta en cada archivo. Guardar las opciones y leer portadas seguidas es más ligero, sobre todo en tarjetas con muchos juegos.

**🎮 Loader NGCD 13**: sin cambio en la 1.2.

**🧩 CPLD 00.03**: sin cambio (el original).

### NGCD 13 (loader NGCD 13 · MCU NGCD 00.12 · CPLD 00.03)

**🎮 Loader NGCD 13** — lo que cambió en esta versión:
- **Menú dentro del juego**: el loader dibuja, sobre el juego en pausa, el menú con **Cheats** (se activan y desactivan en el momento en que los marcas) y los **DIP switches** de ese juego, usando la capa de texto de la consola, en el formato visual del ODE y traducido al portugués, español e inglés.
- **DIPs guardados por juego**: la elección de los DIP switches se guarda en la carpeta `.dips` (un archivo por juego, por NGH) y vuelve sola la próxima vez. Guarda en silencio, solo lo que cambió.
- La pantalla del SD Loader muestra la versión como **NGCD 00.13**.

**⚙️ MCU NGCD 00.12** — **sin cambio en la 1.1.** Es nuestro **00.12** del lanzamiento 1.0 (los comandos de archivo, el *seek* y el espacio de la tarjeta SD; la versión de furrtek es la **00.11**). Las novedades del MCU 00.12 están en el changelog de la **1.0**, más abajo.

**🧩 CPLD 00.03** — sin cambio (el original).

### NGCD 00.12 (loader NGCD 12 · MCU NGCD 00.12 · CPLD 00.03)

**⚙️ MCU NGCD 00.12 — nuestro MCU.** Partimos del **00.11** de furrtek y creamos el **00.12**, que añade:
- 📁 **Comandos de archivo** para el menú: abrir, leer en cualquier punto (*seek*), grabar, listar carpetas, crear carpetas, borrar y renombrar.
- 📊 **Espacio de la tarjeta SD** (total y libre).
- Es lo que permite los medios en `.media`, los paquetes de portadas, las opciones en `.config`, el gestor de partidas, la extracción de la BIOS y la actualización desde el menú. Compatible con todo lo que hacía el MCU 00.11.

**Loader NGCD 12**
- ⏳ **Los juegos vuelven a mostrar la pantalla de carga estándar del Neo Geo CD** al abrirlos desde el menú NGCD (como en el firmware original). Solo el propio menú carga sin ella.
- 🎮 **"Quit game" en el menú del juego vuelve al menú NGCD** (el `BOOT.ISO`), y ya no a la lista de carpetas del SD Loader. En modo seguro sigue en el menú del SD Loader.
- La pantalla del SD Loader muestra la versión como **NGCD 00.12**.
- 🚀 **Carga el menú NGCD solo al encender**, desde la carpeta `.boot` (o `_BOOT`, en tarjetas antiguas).
- 🛟 **Modo seguro**: manteniendo A, B, C o D al encender, va directo al menú original del SD Loader.
- **Pantalla de aviso** cuando la tarjeta no tiene el menú: **A** = menú del SD Loader, **C** = actualizar con el `.WAD` de la raíz.
- **Lectura silenciosa** a petición del menú (sin lluvia al leer la tarjeta).
- LED con la opción **Apagado**.
- Región, animación al encender y LED elegidos en el menú valen ya en el próximo juego.

---

## 🛠️ Herramientas (página, generate_usb.py)

### 📅 Noviembre de 2026 (menú 1.0)
- **Página**: la cabecera muestra la versión del menú (1.0) y del firmware, la de esta página y la de la tarjeta alineadas.
- **Página — Renombrar**: 5 estilos de nombre (simple, americano, original, compacto y Redump completo), lista separada en identificados, confirmar versión y no identificados, elección de la versión buscando en Redump, y el `.bat` no sobrescribe nada que ya exista.
- **Página — Medios → Textos**: **Copiar** (Sí/No) e **Idioma de los textos** (el del menú u otro). Textos de los juegos también en inglés y español, con los nombres de Redump como alias.
- **Página — Renombrar**: cada carpeta dice en palabras qué le pasa (encontrada en Redump, con lo que sale del nombre letra a letra; varias versiones para elegir; fuera de la lista; nada cambia).
- **Página**: aviso en la pantalla inicial cuando hay carpetas renombradas o nuevas desde la última grabación — el menú solo muestra sus portadas después de **Grabar** de nuevo.
- **Página — ODE**: boot y WAD iguales a los de la tarjeta ya vienen marcados como **No** (otros, **Sí**).
- **Página y `generate_usb.py`**: los archivos sueltos de `.media` usan el nombre de la carpeta cortado en 31 letras, el mismo del pak y de la lista (el SD Loader solo abre rutas de hasta 59 letras).
- **Página y `generate_usb.py`**: **Formato de portadas y pantallas: PAK o Individual**, con la conversión de lo que ya está en la tarjeta (`--individual` en el generador).

### 📅 Noviembre de 2026 (menús 0.52 a 0.63)
- **`generate_usb.py` rehecho con el esquema de la página** (`.boot`, `.media`, `.config`) y ahora **arregla los discos** para el SD Loader: `.chd` (chdman), `.nrg`, `.img` + `.ccd`, `.iso`/`.img`/`.bin` sin `.cue`, `.iso` + mp3/ogg/flac (las pistas pasan a `.wav`), `.zip`/`.7z`, juego suelto en la raíz y `.cue` con TAB.
- La página **solo copia** el menú y el firmware de la carpeta del kit, y solo cuando cambiaron; grabar de nuevo no regraba lo que ya está en la tarjeta.
- La página copia el menú a `.boot` y avisa cuando la consola todavía tiene el loader antiguo.
- Portadas de 96 con 16 paletas para el Carrusel, creadas también para las portadas que ya están en la tarjeta.

### 📅 Noviembre de 2026 (menús 0.6 a 0.30)
- **Página web** que graba la tarjeta entera: Paso a paso, Cómo usar, Manual, Novedades, Renombrar carpetas, Buscar el juego (para el juego sin portada), avisos de nombres de más de 25 letras y de más de 200 juegos, oír las músicas del menú.
- **`generate_usb.py`**: portadas, pantallas, vídeos y textos de los juegos, con el asistente por pasos.
