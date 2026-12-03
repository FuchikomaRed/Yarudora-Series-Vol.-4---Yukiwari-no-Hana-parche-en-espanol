# Yukiwari no Hana (PS1) — Traducción al español

Traducción no oficial al español de España de **Yarudora Series Vol. 4: Yukiwari no Hana** (雪割りの花, PlayStation, 1998, Sugar & Rockets / Production I.G), versión japonesa de 2 discos (SCPS-10069 / SCPS-10070).

Versión del parche: **v1.0** · Fecha: 2026-12-03

![Antes y después](capturas/comparativa.png)

> **Versión 1.0.** Todo el guion de los dos discos está traducido e insertado y el juego se ha probado en emulador y jugado por el traductor. Si encuentras algún error, abre una *issue* (hay una plantilla en `docs/`) y se corregirá en una versión posterior.

## Qué incluye
- **Guion completo** de los dos discos: las 25 escenas con todas sus ramas, opciones de respuesta y finales buenos y malos.
- **Salmo inicial** (Salmos 120:1-2, versión Reina-Valera 1909) redibujado dentro del vídeo de apertura.
- **Menús y sistema**: título, opciones, controles, guardar/cargar/repetir, avisos de la tarjeta de memoria, aviso de cambio de disco, aviso de guardado de cada escena, fecha y hora en pantalla, nombres de los fondos de pantalla y menú de Extras con su galería.
- **Gráficos con texto redibujados** con tildes, eñes y signos ¿ ¡: botones del título, «DISCO 1/2», «Pulsa el botón Start», pantallas de datos, miniaturas de guardado, «Progreso», títulos de los 32 finales malos y de los 5 buenos, controles y avisos.
- **Subtítulo en español** bajo el logotipo japonés: «La flor que brota en la nieve».
- **Créditos finales**: cargos, encabezados y personajes del reparto en español; los nombres del equipo se conservan en japonés.
- Fuente del juego ampliada con tildes, eñes, signos de apertura y comillas latinas.

## Qué necesitas
- Tu propia copia del juego en **BIN/CUE** (una pista por disco, nombres de Redump). No se incluye.
- Comprueba que tu imagen coincide con esta versión:

| Disco | Archivo | SHA-1 | CRC32 |
|---|---|---|---|
| 1 | Yarudora Series Vol. 4 - Yukiwari no Hana (Japan) (Disc 1).bin | `bd9e9685f57b24bc6ed14344e53ce7136ffa8d71` | `93D44422` |
| 2 | Yarudora Series Vol. 4 - Yukiwari no Hana (Japan) (Disc 2).bin | `5ecc6168144713df151aea545e16b972a75195c8` | `F1AFB62F` |

- **Python 3** para el aplicador (o cualquier programa que aplique parches BPS).

## Instalación

### Windows
1. Descarga y descomprime el último archivo de [Releases](../../releases).
2. Haz doble clic en **`parche/Aplicar_en_Windows.bat`**.
3. Arrastra a la ventana el `.cue` (o el `.bin`) original de un disco y pulsa Intro.
4. Se crearán `Yukiwari no Hana (ES v1.0) (Disco N).bin` y su `.cue` junto a tu original. Repite con el otro disco.

### macOS
1. Descarga y descomprime el último archivo de [Releases](../../releases).
2. Haz doble clic en **`parche/Aplicar_en_Mac.command`**. Si macOS lo bloquea: clic derecho → *Abrir* → *Abrir*.
3. Arrastra a la ventana el `.cue` (o el `.bin`) original de un disco y pulsa Intro.
4. Se crearán `Yukiwari no Hana (ES v1.0) (Disco N).bin` y su `.cue`. Repite con el otro disco.
- Si no tienes Python 3, el script te indicará cómo instalarlo.

### Terminal (macOS, Linux o Windows)
```bash
python3 parche/aplicar_traduccion.py "/ruta/completa/a/Yarudora Series Vol. 4 - Yukiwari no Hana (Japan) (Disc 1).cue"
```

El aplicador reconoce el disco y comprueba el original y el parche. Después verifica el resultado y genera un único `.bin` con su `.cue`. Nunca modifica tu original ni sobrescribe un resultado anterior.

### Parche BPS manual
Aplica `Yukiwari_ES_v1.0_Disco1.bps` / `Yukiwari_ES_v1.0_Disco2.bps` al `.bin` correspondiente con [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), Flips o [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher). Después crea un `.cue` con:
```
FILE "nombre_del_bin_parcheado.bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```

| Resultado | SHA-1 | CRC32 |
|---|---|---|
| Disco 1 v1.0 | `c814d56f17d86a652821ff07db40cf9379c75b4d` | `572C160A` |
| Disco 2 v1.0 | `cfa8fdd78f128f98ddbccad8569a739973e3b306` | `00E7E5F2` |

## Cómo jugar
- Probado en **RetroArch + PCSX ReARMed** con BIOS japonesa.
- Carga el `.cue` traducido. Para cambiar de disco cómodamente, crea un `.m3u` con los dos `.cue`:
  ```
  Yukiwari no Hana (ES v1.0) (Disco 1).cue
  Yukiwari no Hana (ES v1.0) (Disco 2).cue
  ```
- Activa la tarjeta de memoria. Al final del disco 1, responde **«Sí»** a «¿Guardar recuerdos hasta aquí?» y guarda; después carga el disco 2 y elige **«Continuar»** con esa partida.
- Las partidas guardadas con versiones de prueba anteriores conservan el nombre con el que se crearon (por ejemplo «主人公»). Las partidas nuevas usan «Prota».

## Decisiones de traducción

| Elemento | Decisión | Motivo |
|---|---|---|
| Nombres de personajes | Romanización habitual sin macrones: Kaori Sakuragi, Takashi Date, Miyuki y Yuichi Kobayashi… | Preferencia del proyecto |
| 雪割り草 | «hepática», «una flor que brota abriéndose paso en la nieve» | Es la flor real (*Hepatica*) que da título al juego |
| プロポーズ | «petición de mano» / «pedirle la mano» | Decisión del proyecto |
| Nombre por defecto del protagonista | «Prota» | Igual que en el resto de la serie |
| Salmo inicial | Reina-Valera 1909 | Traducción clásica de dominio público |
| Logotipo «雪割りの花» | Se mantiene, con el subtítulo «La flor que brota en la nieve» | Es un logotipo |
| Menús y sistema | Mismos términos que en *Sampaguita*, *Double Cast* y *Kisetsu wo Dakishimete* | Coherencia con la serie Yarudora |
| Fecha en pantalla | Orden mes/día del original («11/14 a. m. 10 h…») | El orden lo fija el código de dibujo |
| «Scenario», «Bad End», «SAVE MENU», «DATA 1–5» | Se mantienen en inglés | Ya están en inglés en el original / huecos fijos |
| Nombres del equipo en los créditos | Se mantienen en japonés | Solo se traducen cargos, encabezados y personajes |
| Mensajes internos de error del motor | Se mantienen en japonés | Solo para depuración; no salen en una partida normal |

Glosario completo: [`docs/glosario_v1.0.csv`](docs/glosario_v1.0.csv) · Decisiones: [`docs/decisiones_de_traduccion.md`](docs/decisiones_de_traduccion.md) · Voz de cada personaje: [`docs/criterios_de_estilo.md`](docs/criterios_de_estilo.md)

## Problemas conocidos
- Los créditos finales solo salen tras un final bueno; se han comprobado fuera del juego y por el traductor, no en las pruebas automáticas. Si ves algo raro, repórtalo.
- Los nombres de los fondos de pantalla son cortos y sin tildes por el poco espacio que deja el ejecutable.
- Ninguno conocido que impida jugar.

## Cómo reportar un fallo
Abre una *issue* (plantilla en [`docs/plantilla_issue_reportar_fallo.md`](docs/plantilla_issue_reportar_fallo.md)) e incluye:
- Versión del parche y emulador o consola, con versión y núcleo.
- Dónde ocurre: disco, escena, pantalla, qué estabas haciendo.
- Qué esperabas y qué viste: texto cortado, sin traducir, errata, cuelgue…
- Captura y, si puedes, partida guardada o estado de RetroArch justo antes del fallo.
- Si es un cuelgue: ¿ocurre también con el juego original?

Las erratas y sugerencias de estilo también son bienvenidas.

## Uso de herramientas de IA
Este proyecto se ha realizado **con ayuda de herramientas de inteligencia artificial** (Claude, de Anthropic). La IA ha intervenido en el análisis técnico del disco, en la traducción del guion, los menús y el sistema, y en el ajuste de longitud de los mensajes. También ha creado las herramientas de inserción, de redibujado de gráficos y de recodificación de vídeo, y las pruebas automáticas en emulador. Todo el trabajo se ha revisado y dirigido a mano por FuchikomaRed, que ha jugado los dos discos para comprobarlo.

## Créditos
Traducción, herramientas y pruebas: FuchikomaRed

- Fuentes usadas en los gráficos: Liberation Sans/Serif (OFL), Noto Sans/Serif CJK (OFL), DejaVu Sans (licencia libre Bitstream Vera/DejaVu).
- Texto del salmo: Reina-Valera 1909 (dominio público).
- Juego original © 1998 Sony Computer Entertainment / Sugar & Rockets / Production I.G.

## Aviso legal
Proyecto de aficionados sin ánimo de lucro, no afiliado a Sony Interactive Entertainment, Sugar & Rockets ni Production I.G. No se distribuye ningún contenido con derechos de autor: solo diferencias binarias. Necesitas tu propia copia legal del juego.

## Historial de versiones
Ver [CHANGELOG.md](CHANGELOG.md).
