<div align="center">

# Torrecillas OS

**Un escritorio de verdad dentro de una pestaña del navegador.**

Windows XP renacido en HTML: 21 juegos clásicos, ~75 aplicaciones, terminal,
Paint y mi portfolio. Sin instalar nada, sin cuentas, sin servidor.

[![Versión](https://img.shields.io/badge/versión-0.80.0-7c8cff)](#historial)
[![PWA](https://img.shields.io/badge/PWA-instalable%20y%20sin%20conexión-2ea44f)](#instalarlo-como-app)
[![Dependencias](https://img.shields.io/badge/dependencias-0-blue)](#cómo-está-hecho)
[![Build](https://img.shields.io/badge/build-ninguno-lightgrey)](#cómo-está-hecho)
[![Idiomas](https://img.shields.io/badge/idiomas-es%20·%20en%20·%20ca%20·%20ru-orange)](#idiomas)

### [→ Abrirlo ahora en torrecillas.cat](https://torrecillas.cat/)

</div>

![El escritorio con Paint, Tetris y la carpeta de proyectos abiertos](docs/capturas/01-escritorio.png)

---

## Qué es

No es una imitación con capturas de pantalla: es un escritorio que funciona.
Las ventanas se arrastran, se redimensionan, se minimizan y se apilan; los
iconos se mueven por el escritorio y se tiran a la papelera; la barra de tareas
recuerda lo que tienes abierto y te lo devuelve cuando vuelves.

Y el fondo está vivo: en la colina de Bliss las nubes cruzan el cielo, su sombra
recorre la hierba y la luz sigue tu hora. Amanece por el valle, atardece tras la
cresta y de noche salen las estrellas y la luna, en la fase que toca hoy. Si
prefieres el Bliss de siempre, en *Ajustes → Fondo* puedes dejar el cielo fijo
(amanecer, día, atardecer o noche) y parar las nubes.

Todo eso vive en **un solo archivo `index.html`**. Sin React, sin webpack, sin
`npm install`. Lo abres con doble clic y funciona.

## Capturas

<table>
<tr>
<td width="50%"><img src="docs/capturas/02-menu-inicio.png" alt="Menú Inicio abierto con las categorías de aplicaciones"><br><sub><b>El menú Inicio</b> — con buscador: escribes y encuentra juegos, apps y proyectos.</sub></td>
<td width="50%"><img src="docs/capturas/03-proyectos.png" alt="Carpeta Proyectos con webs de clientes y subcarpetas"><br><sub><b>Proyectos</b> — mi portfolio como una carpeta del explorador, con ficha de propiedades.</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/capturas/04-buscaminas.png" alt="Buscaminas con el tablero en fácil"><br><sub><b>Buscaminas</b> — tres dificultades, banderas y cronómetro.</sub></td>
<td width="50%"><img src="docs/capturas/05-tetris.png" alt="Tetris con marcador de líneas, puntos y nivel"><br><sub><b>Tetris</b> — bolsa de siete, pieza siguiente y niveles.</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/capturas/06-paint.png" alt="Paint con su paleta y herramientas de dibujo"><br><sub><b>Paint</b> — pinceles, formas, texto, capas de fondo y exportar a PNG.</sub></td>
<td width="50%"><img src="docs/capturas/07-terminal.png" alt="Terminal mostrando los comandos ver y proyectos"><br><sub><b>Símbolo del sistema</b> — con <code>help</code>, <code>ver</code>, <code>proyectos</code> y unos cuantos secretos.</sub></td>
</tr>
<tr>
<td colspan="2"><img src="docs/capturas/08-fichas.png" alt="Fichas de estudio con el mazo de inglés a español"><br><sub><b>Fichas de estudio</b> — repaso espaciado estilo Anki, con 4.229 palabras de inglés→español de serie e importación de <code>.apkg</code>.</sub></td>
</tr>
</table>

## Qué hay dentro

### 21 juegos

Snake · Tetris · Flappy Bird · Arkanoid · Invaders · Buscaminas · Pong · 2048 ·
Tres en raya · Conecta 4 · Memoria · Solitario · Pinball · Sudoku · Simon ·
Ajedrez · Mahjong · Damas · Reversi · Ahorcado · Sopa de letras

Los 21 guardan marca en el **Salón de la fama**, con récord separado por
dificultad donde tiene sentido (Buscaminas, Sudoku, Mahjong y Sopa de letras).

### ~75 aplicaciones

| | |
|---|---|
| **Clásicos de la época** | Paint, Bloc de notas, Calculadora, WordArt, MSN Messenger, Winamp, Outlook Express, Netscape Navigator, eMule, Encarta 99, Regedit, Desfragmentador, Loquendo |
| **Día a día** | Tareas, Lista de la compra, Gastos, Gastos compartidos, Agenda, Recetas y menú semanal, Hábitos, Notas en Markdown, Hoy |
| **Utilidades** | Hoja de cálculo, Graficadora de funciones, Conversor de unidades, Tabla periódica, Calculadoras de hipoteca/IVA/%/fechas, Comparador de precio por unidad, Validador de NIF/NIE/CIF/IBAN, Generador de QR y lector, Gestor de contraseñas, Carpetas ZIP, Escáner a PDF |
| **Creatividad** | Retoques de imagen, Pixel Art, Generador de memes, Caja de ritmos, Piano, Caleidoscopio, Photo Booth, Grabadora |
| **Del mundo real** | El tiempo, Aviso de lluvia por radar, Precio de la luz (PVPC), Precio de la gasolina, Calidad del aire, Escáner de etiquetas de productos |
| **Lectura y estudio** | Lector de EPUB y PDF, Fichas de estudio (Anki) |

### Mi portfolio

La carpeta **Proyectos** tiene dentro:

- **WEBS** — las páginas web que he hecho: Woodpecker's, Restaurante Tottori,
  Miami Lounge y **Gavá City** (toda Gavà en 3D, calle a calle).
- **APPS** — mis aplicaciones: SolutionCar, VeloxFinder, **English Express**
  (inglés) y **Кириллица Экспресс** (ruso).
- **JUEGAZOS** — mis 9 juegos web publicados aparte, siempre a pantalla
  completa: Karts Racing, Cursa Mossos 5k, SuperOffRoad, Army Moves, Puños de
  Barrio, Prince of Persia, **Gavá Circuit** (carreras por las calles reales de
  Gavà, con icono propio en el escritorio), **Shotter de Barrio** y **Ajedrez**.
- **Aplicaciones Garmin** — mi página de desarrollador (TorrecillasLabs) en la
  tienda **Garmin Connect IQ**, con todas mis apps y esferas al día.

Las fichas de WEBS y APPS tienen su diálogo de propiedades al estilo XP. En el
ordenador se abren, igual que Garmin, en una **ventana nueva del navegador** que
ocupa toda la pantalla, sin pestañas ni barras de herramientas
(`abrirEnVentana()`). En el **móvil** se abren **a pantalla completa**, como los
juegazos (`abrirProyecto()`), y el gesto atrás vuelve al escritorio. Garmin es la
excepción: su tienda no deja que otra página la muestre dentro, así que en el
móvil se abre en una pestaña.

## Instalarlo como app

Es una PWA completa. En el navegador aparecerá el botón de instalar (o tienes el
icono **Instalar app** en el escritorio).

Una vez instalada:

- **Funciona sin conexión.** Entera. Los juegos, las notas, el lector, todo.
- **Atajos en el icono.** Pulsación larga y vas directo a Tareas, Lista de la
  compra, Gastos o Notas.
- **Compartir con la app.** Mandas una imagen, un EPUB, un PDF, un texto o un
  enlace desde cualquier sitio del móvil y se abre aquí.
- **Abre archivos.** Los `.epub` y `.pdf` del sistema se pueden abrir con
  Torrecillas OS.
- **JUEGAZOS a pantalla completa.** Igual que en el navegador: se abren dentro
  de la propia página, tapándolo todo (`abrirJuegoAAA()`). En el móvil, el gesto
  atrás cierra el juego. En el ordenador, Esc no lo cierra (en casi todos es la
  pausa): en Chrome y Edge se sale manteniéndolo pulsado, y en los demás con una
  pulsación; el juego sigue ahí, con una ✕ para cerrarlo y un botón para volver a
  la pantalla completa. En iPhone no hay pantalla completa: queda la ✕.

### Actualizaciones

El *service worker* nunca se activa a la brava. Cuando hay versión nueva se
queda **en espera** y la página te ofrece un botón *Actualizar*: así una ventana
que llevas abierta no se queda con el JavaScript viejo y los recursos nuevos
mezclados.

## Tus datos son tuyos

No hay servidor ni cuentas en la nube. Todo lo que escribes se queda en el
`localStorage` de tu navegador.

Lo único que sale es un recuento de visitas con **Cloudflare Web Analytics**,
sin cookies: no guarda nada en tu navegador, no te sigue de una visita a otra
y no sabe qué apps abres ni qué escribes. Solo ve la visita (procedencia,
país, tipo de dispositivo y tiempos de carga). Con «Do Not Track» activado no
se carga.

Si quieres, puedes crear una **cuenta local cifrada**: se protege con una
contraseña y todo lo guardado se cifra con **PBKDF2 + AES-GCM** dentro del
propio navegador. También puedes exportar e importar tus datos como un archivo,
en claro o cifrado.

### Sincronizar entre tus dispositivos (opcional)

Sigue sin haber servidor: en **Ajustes → Sincronización** enlazas una carpeta
del disco (puede ser una que ya sincronicen Dropbox, Drive o OneDrive) y ahí se
guarda un fichero cifrado con el mismo formato que la copia de seguridad
manual. Aviso honesto: usa la *File System Access API*, así que solo funciona
en Chrome, Edge u Opera de escritorio y Android — no en Firefox ni en
Safari/iPhone.

## Idiomas

Español, inglés, catalán y ruso. Se detecta el del navegador y se puede cambiar
en Ajustes.

## Cómo está hecho

**Un archivo. Cero dependencias. Cero build.**

```
index.html              todo: HTML, ~300 KB de CSS y ~1,5 MB de JavaScript
sw.js                   service worker (caché y actualizaciones)
manifest.webmanifest    identidad de la PWA, atajos y share target
fonts/                  Orbitron y Rajdhani en woff2
icon-*.png, og.png      iconos e imagen para redes
tools/                  scripts sueltos para generar iconos y recursos
docs/capturas/          las capturas de este README
```

Nada de framework: JavaScript a pelo con el DOM. Suena a mucho para 2 MB, pero
se sirve en **575 KB comprimido**, pinta el primer contenido en **~300 ms** y el
navegador tarda **26 ms** en parsear todo el JavaScript. Que sea un solo archivo
es justo lo que hace que funcione sin conexión desde el primer segundo.

Detalles que quizá te interesen si abres el código:

- **Vanilla y comentado en español.** Los comentarios explican *por qué* está
  hecho así, no *qué* hace la línea.
- **Estrategia de caché** *stale-while-revalidate* para todo, documento
  incluido: la copia guardada se pinta al instante y el refresco va por detrás.
  Las fuentes y los iconos se sirven como inmutables dentro de cada versión.
- **El fondo Bliss va por capas** (sección `§ BLISS VIVO`). Cielo, estrellas,
  luna, nubes y colina son elementos distintos y lo único que se anima es
  `transform`, así que las nubes las mueve la GPU sin repintar nada. Los colores
  son variables CSS `--bl-*` que `blissActualiza()` recalcula una vez por minuto
  a partir de la altura del sol (latitud de Gavà, reloj del visitante: no se
  pide ubicación). El cielo se pausa cuando una ventana maximizada lo tapa.
- **Las ventanas se animan solo con `transform`**: al minimizar vuelan hasta su
  botón de la barra de tareas y al maximizar o encajar en un borde usan FLIP
  (`_winFlip`). Todo respeta `prefers-reduced-motion`.
- **Los datos estructurados** (JSON-LD de schema.org) van escritos a mano en el
  HTML para los rastreadores que no ejecutan JavaScript.

### Trastear con él

No hace falta nada instalado. Como el *service worker* y el manifest necesitan
un origen `http(s)`, levanta un servidor cualquiera:

```bash
python3 -m http.server 8000
# y abre http://localhost:8000
```

Para publicar: sube los archivos tal cual. Es estático.

### Añadir un juegazo o un proyecto

Las fichas de **JUEGAZOS** y de **WEBS** y **APPS** salen de dos arrays de
`index.html`: `juegazosApps` y `proyectosApps`. Para añadir una, hay que tocar
**tres sitios** (búscalos por el nombre). Las apps de Garmin ya no se listan a
mano: **Aplicaciones Garmin** enlaza a la página del desarrollador en la tienda
(`GARMIN_DEV_URL`), así que una app nueva aparece sola en cuanto Garmin la publica.

1. **La ficha**, al final de su array:

   ```js
   {id:'tekken',label:'Puños de Barrio',icon:LINK_ICONS.tekken,link:'https://tekken.torrecillas.cat'}
   ```

   Pon como `label` el título que muestra la propia web del juego o proyecto.
   Si es un juegazo y su manifest pide `"orientation": "landscape"`, añade
   `apaisado:true`: en el móvil se gira la pantalla al empezar. Si usa algún
   permiso del navegador (la ubicación, por ejemplo), que esté en
   `JUEGAZO_PERMISOS`: dentro de un marco se le niega sin avisar.
   Un proyecto lleva `carpeta:'webs'` o `carpeta:'apps'`, que dice dónde sale, y
   `alias` si su nombre no es lo que alguien escribiría en el buscador (la app de
   ruso lleva `alias:'ruso cirílico'`). En el móvil se abre a pantalla completa
   como un juegazo, así que lo de `JUEGAZO_PERMISOS` vale también para él; y si
   la web no deja que otra página la muestre dentro (cabecera `X-Frame-Options`
   o `frame-ancestors`), saldrá en blanco. Lleva además los datos de su ficha de
   Propiedades (`type`, `tech`, `desc`…): copia los de una ficha que ya exista.

2. **Su icono**, en `LINK_ICONS`, justo encima de `proyectosApps`. **Nada de
   emoji**: cada dispositivo los pinta a su manera, y sin fuente de emoji salen
   como un cuadrado vacío (a 🪖 y 🪪 les pasaba hasta en Windows 10). Se dibuja
   en SVG con `GI('…')`, siguiendo el mismo estilo que los iconos de los 21 juegos
   (`GAME_ICONS`):
   - lienzo `viewBox="0 0 32 32"`, con un fondo `<rect width="32" height="32" rx="5">`
     de color saturado;
   - formas planas, un contorno oscuro fino (`stroke-width` entre .6 y .9) y un
     brillo blanco semitransparente arriba;
   - nada pegado a los bordes del lienzo, porque las esquinas del fondo son redondas;
   - pocos detalles, para que se reconozca a 16 px en el buscador del menú Inicio.

   Antes de darlo por bueno, míralo a 128, 48 y 16 px. Las fichas que ya traen
   el logo del cliente en PNG (Miami Lounge, SolutionCar, VeloxFinder) lo llevan
   incrustado como `<img src="data:image/png;base64,…">`, que también vale.

3. **Los datos estructurados** (JSON-LD) al principio del `<head>`: añade la
   misma entrada a su lista (`#juegos-aaa` o proyectos), con el siguiente
   `position`. Tienen que cuadrar una a una con los arrays.

Después, sube `APP_VERSION` (ver abajo) para que a quien tenga la web abierta
o instalada le salga el aviso de actualización.

### Estadísticas de visitas

Cloudflare Web Analytics, en un `<script>` corto al final del `<head>` de
`index.html`, activo desde la 0.77.0. Los datos se ven en Cloudflare →
**Web Analytics → torrecillas.cat** (el dominio no pasa por Cloudflare: sigue en
GitHub Pages). El token es el de **Manage site** (`data-cf-beacon='{"token": "…"}'`)
y va en `TOKEN`; dejarlo vacío lo apaga. No se pega el código de Cloudflare tal
cual: este hace lo mismo y además filtra el dominio, «Do Not Track» y el modo SPA.

Solo se carga en `torrecillas.cat` (nunca en local ni en `*.github.io`) y
respeta «Do Not Track». Va con `spa:false`: Torrecillas OS es una sola página y
la URL cambia sin que nadie navegue (el historial de los juegazos, la limpieza
de `?app=`), así que con el modo SPA de Cloudflare saldrían visitas de más.

### Subirlo a GitHub

Los commits los haces tú, a tu nombre:

```bash
bash subir_a_github.sh
```

El script hace el commit con tu identidad y lo sube a GitHub, y GitHub Pages
publica torrecillas.cat. Si GitHub tiene cambios que no están en tu carpeta,
te pregunta qué hacer. Si eliges unirlos, en los ficheros que chocan gana tu
versión local.

> [!IMPORTANT]
> Al desplegar, sube `APP_VERSION` **en los dos sitios a la vez**:
> `index.html` y `sw.js`. Si no coinciden, el aviso de actualización no salta.

## Historial

La versión vive en `APP_VERSION`. La actual es la **0.80.0**.

---

<div align="center">

Hecho con cariño y mucha nostalgia por **[Alejandro Torrecillas](https://torrecillas.cat/)**

<sub>Windows XP y Bliss son marcas de Microsoft. Esto es un homenaje sin ánimo de lucro.</sub>

</div>
