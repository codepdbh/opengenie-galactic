# OpenGenie Galactic

**Español** · [English](#english)

Un motor libre para Android que juega a *Star Wars: Galactic Battlegrounds*
(con *Clone Campaigns*) **desde tu propia copia del juego**. Es el motor de
[OpenAoK Android Evolved](https://github.com/codepdbh/openaok-android-evolved),
escrito desde cero en C++20 y SDL 2, compilado como una app aparte.

> Este repositorio **no contiene ningún archivo del juego**: ni gráficos, ni
> sonidos, ni textos, ni campañas, ni ejecutables. Sin una copia propia del
> juego instalada en tu ordenador, la app no tiene nada que mostrar.
>
> Proyecto de aficionados, sin relación con Lucasfilm, LucasArts, Disney ni
> Ensemble Studios. Los nombres de los juegos se usan solo para decir con qué
> datos funciona.

## Estado

En desarrollo. Probado en un Redmi Note 8 (64 bits) y, en parte, en un
Samsung S25:

- El lanzador, el menú principal y la configuración de la partida, con el arte
  y los textos de tu copia.
- Una partida en un mapa aleatorio contra el ordenador: el mapa con sus
  árboles, minas, animales y holocrones; los trabajadores con su retrato y sus
  órdenes; los edificios de cada civilización; los recursos y el minimapa.
- La IA del ordenador lee los scripts de tu copia: recoge, construye y entrena.
- Las listas de campañas, y cargar una misión.

Falta: las sombras de minas y árboles, los botones del minimapa, más pruebas
de las campañas, y más. El avance está en [docs/ROADMAP.md](docs/ROADMAP.md).

## Descargas

En [Releases](../../releases) hay dos APK:

- **OpenGenie-Galactic.apk** — para teléfonos de 64 bits (arm64). Es la
  probada.
- **OpenGenie-Galactic-32bit-experimental.apk** — para teléfonos de 32 bits
  (armeabi-v7a). Experimental: compila, pero **no se ha probado** en ningún
  teléfono. Se instala como una app aparte.

## Cómo se usa
1. Prepara los archivos y carpetas de la siguiente manera:

   - `./build/OpenAoK-data` (copia toda la carpeta `OpenAoK-data` preparada según las instrucciones de [OpenAoK Android Evolved](https://github.com/codepdbh/openaok-android-evolved))
   - `./original_game_1999` (copia aquí los datos de tu propio CD de AOE)
   - `./Star Wars Galactic Battlegrounds` (carpeta del juego instalado, incluyendo *Clone Campaigns*)

   ```sh
   ./build.sh
   ```
   
2. Prepara los datos desde tu copia instalada:

   ```sh
   python tools/evolved/prepare_swgb.py --game "RUTA/Star Wars Galactic Battlegrounds/Game"
   ```

   Escribe `build/OpenSWGB-data`. Tu copia no se modifica. Los tipos de letra
   se toman de los datos de The Age of Kings (`build/OpenAoK-data`, o la
   carpeta que indiques con `--fonts`): prepáralo en el paso 1

3. Copia todo lo que hay dentro de `build/OpenSWGB-data` en la memoria del
   teléfono, en la carpeta `aokandroidevolved/swgb`.

4. Instala la APK de OpenGenie Galactic y ábrela. La primera vez comprueba
   todos los archivos.

## Compilar

```sh
cd android && ./fetch_deps.sh
OPENAOK_GAME=swgb ./gradlew assembleRelease
```

JDK 21, SDK 36 y NDK 28.2 (ver `android/README.md`). Sin `OPENAOK_GAME` se
compila OpenAoK Evolved (The Age of Kings y The Conquerors).

## Licencia

MIT (ver [LICENSE](LICENSE)); las bibliotecas de terceros, con las suyas en
`LICENSES/`.

---

## English

A free engine for Android that plays *Star Wars: Galactic Battlegrounds*
(with *Clone Campaigns*) **from your own copy of the game**. It is the engine
of [OpenAoK Android Evolved](https://github.com/codepdbh/openaok-android-evolved),
written from scratch in C++20 and SDL 2, built as an app of its own.

> This repository holds **no file of the game**: no graphics, sounds, text,
> campaigns or executables. Without your own copy of the game installed on a
> computer, the app has nothing to show.
>
> A fan project, not affiliated with Lucasfilm, LucasArts, Disney or Ensemble
> Studios. The games' names are used only to say which data it works with.

### Status

In development. Tested on a Redmi Note 8 (64-bit) and, in part, on a Samsung
S25:

- The launcher, the main menu and the game setup, with your copy's art and
  text.
- A random map game against the computer: the map with its trees, mines,
  animals and holocrons; workers with their portrait and commands; each
  civilisation's buildings; resources and the minimap.
- The computer player reads your copy's AI scripts: it gathers, builds and
  trains.
- The campaign lists, and loading a mission.

Still missing: shadows for mines and trees, the minimap's buttons, more
testing of the campaigns, and more. Progress is in
[docs/ROADMAP.md](docs/ROADMAP.md).

### Downloads

[Releases](../../releases) has two APKs:

- **OpenGenie-Galactic.apk** — for 64-bit phones (arm64). This is the tested
  one.
- **OpenGenie-Galactic-32bit-experimental.apk** — for 32-bit phones
  (armeabi-v7a). Experimental: it builds, but it **has not been tested** on
  any phone. It installs as an app of its own.

### How to use it
1. Prepare the files and folders as follows:

  ./build/OpenAoK-data (Copy the entire OpenAoK-data folder prepared as instructed in [OpenAoK Android Evolved](https://github.com/codepdbh/openaok-android-evolved))
  ./original_game_1999 (copy your own CD's AOE into here)
  ./Star Wars Galactic Battlegrounds (Installed game folder, including Clone Campaigns)
  
  ```sh
  ./build.sh
  ```
  
2. Prepare the data from your installed copy:

   ```sh
   python tools/evolved/prepare_swgb.py --game "PATH/Star Wars Galactic Battlegrounds/Game"
   ```

   It writes `build/OpenSWGB-data`. Your copy is not changed. The fonts come
   from The Age of Kings' data (`build/OpenAoK-data`, or the folder given with
   `--fonts`): prepare it in step 1

3. Copy everything inside `build/OpenSWGB-data` to the phone's storage, into
   the folder `aokandroidevolved/swgb`.

4. Install the OpenGenie Galactic APK and open it. The first time, it checks
   every file.

### Building

```sh
cd android && ./fetch_deps.sh
OPENAOK_GAME=swgb ./gradlew assembleRelease
```

JDK 21, SDK 36 and NDK 28.2 (see `android/README.md`). Without
`OPENAOK_GAME` it builds OpenAoK Evolved (The Age of Kings and The Conquerors).

### License

MIT (see [LICENSE](LICENSE)); third-party libraries under their own, in
`LICENSES/`.
