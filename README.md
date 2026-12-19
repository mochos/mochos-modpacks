# Mochos Modpacks

Repositorio público con los modpacks oficiales de **Mochos Studio** que aparecen en el [Mochos Launcher](https://mochos.xyz).
El launcher lee el archivo [`index.json`](index.json), que se genera automáticamente a partir de la carpeta `modpacks/`.

> **Guías paso a paso:** [cargar o actualizar un modpack](modpacks/README.md) ·
> [publicar un servidor de la comunidad](servidores/README.md) ·
> [cambiar el botón de donación del launcher](launcher/README.md).

## Estructura

```
mochos-modpacks/
├── index.json                  ← generado (no editar a mano)
├── schema/modpack.schema.json  ← esquema de validación de modpack.json
├── schema/servidor.schema.json ← esquema de validación de servidor.json
├── schema/contenido.schema.json ← esquema de mod.json, resourcepack.json y shaderpack.json
├── scripts/build-index.mjs     ← genera y valida index.json
├── scripts/build-contents.mjs  ← genera contents.json de cada modpack (pestaña «Contenido»)
├── scripts/tester-hash.mjs     ← hash de una cuenta para desarrollo.json
├── desarrollo.json             ← cuentas que ven lo que está en desarrollo (hashes)
├── launcher/                   ← ajustes del launcher sin sacar versión (ver launcher/README.md)
│   ├── donacion.json           ← botón de donación: enlace, textos e icono
│   └── iconos/                 ← imágenes propias para el icono (opcional)
├── archivo/                    ← modpacks retirados (copia de seguridad, no salen en el índice)
├── mods/                       ← contenido propio: mods (ver «Contenido propio»)
│   ├── dioaddons_claims/       ← Diorama Addons (Claims, Client Map y Web Map)
│   └── mochoscedula/
│       ├── mod.json
│       ├── description.md
│       ├── icon.png
│       └── builds/mochoscedula-1.0.2-MC1.21.1-neoforge21.1.248.jar
├── resourcepacks/              ← contenido propio: resourcepacks (<id>/resourcepack.json)
├── shaderpacks/                ← contenido propio: shaders (<id>/shaderpack.json)
├── servidores/                 ← servidores de la comunidad (ver más abajo)
│   └── la-linea-rota/
│       └── servidor.json
└── modpacks/
    └── vanilla-mochos/         ← una carpeta por modpack (el nombre = id)
        ├── modpack.json        ← metadatos (obligatorio)
        ├── description.md      ← descripción larga en markdown
        ├── CHANGELOG.md        ← historial de cambios
        ├── contents.json       ← generado: mods, resourcepacks y shaders con su enlace
        ├── icon.png            ← icono cuadrado (recomendado 256×256)
        └── images/
            ├── banner.png      ← imagen de cabecera (recomendado 1600×600)
            └── captura-1.png   ← capturas para la galería
```

> Los archivos pesados (`.mrpack` / `.zip`) **no se suben al repositorio**: se publican como *assets* de una
> [Release de GitHub](https://github.com/mochos/mochos-modpacks/releases) (hasta 2 GB por archivo, gratis).
> Así el repositorio se mantiene ligero y cada versión queda archivada.

## `modpack.json`

```jsonc
{
  "$schema": "../../schema/modpack.schema.json",
  "id": "vanilla-mochos",                 // = nombre de la carpeta
  "name": "Vanilla Mochos",
  "summary": "Frase corta para las tarjetas.",
  "description": "description.md",        // archivo .md o texto directo
  "changelog": "CHANGELOG.md",
  "version": "1.5",                       // cambiarla → el launcher muestra «Actualizar»
  "minecraft": "1.21.4",
  "loader": { "type": "fabric", "version": "0.16.10" },  // vanilla | fabric | quilt | forge | neoforge
  "icon": "icon.png",
  "banner": "images/banner.png",
  "ogImage": "images/og-image.jpg",       // opcional: imagen al compartir en redes (1200×630); si falta, el banner
  "gallery": ["images/captura-1.png"],
  "tags": ["Survival", "Optimizado"],
  "featured": true,                       // aparece destacado en la portada
  "hidden": false,                        // true = oculto en el launcher
  "dev": false,                           // true = en desarrollo (ver «Modo desarrollo»)
  "recommendedRamMb": 4096,
  "source": { ... },                      // ver abajo
  "server": {
    "enabled": true,                      // permite «Crear servidor» desde el launcher
    "address": "mc.mochos.xyz",           // servidor oficial (opcional)
    "recommendedRamMb": 4096,
    "excludeMods": ["iris-", "sodium-"]   // mods que NO se instalan en el servidor (prefijos)
  },
  "links": { "website": "https://mochos.xyz", "discord": "https://discord.mochos.xyz" }
}
```

### Tipos de `source`

| Tipo | Ejemplo | Notas |
|------|---------|-------|
| `mrpack` | `{ "type": "mrpack", "url": "https://github.com/mochos/mochos-modpacks/releases/download/vanilla-mochos-1.5/Vanilla-Mochos-1.21.4-v1.5.mrpack", "sha1": "…" }` | Exportado desde Modrinth App, Prism, etc. **Recomendado.** |
| `curseforge-zip` | `{ "type": "curseforge-zip", "url": "https://github.com/…/pack.zip" }` | Exportado desde CurseForge. Requiere que el launcher tenga API key de CurseForge. |
| `modrinth` | `{ "type": "modrinth", "project": "fabulously-optimized", "version": "abc123" }` | Enlace a un modpack publicado en Modrinth. Sin `version` = siempre la última. |
| `curseforge` | `{ "type": "curseforge", "projectId": 123456, "fileId": 789012 }` | Enlace a un modpack de CurseForge. Sin `fileId` = siempre el último. |

`url` puede ser absoluta o relativa a la carpeta del modpack (p. ej. `"packs/mi-pack.mrpack"`), aunque se recomienda usar Releases.

## Publicar una nueva versión de un modpack

1. Exporta el modpack como `.mrpack` (Modrinth App / Prism Launcher → *Exportar → Modrinth*).
2. Crea una release con el archivo:
   ```bash
   gh release create vanilla-mochos-1.6 Vanilla-Mochos-1.21.4-v1.6.mrpack \
     --repo mochos/mochos-modpacks --title "Vanilla Mochos 1.6" --notes "Cambios…"
   ```
3. En `modpacks/vanilla-mochos/modpack.json` actualiza `version`, `source.url`, `source.sha1`
   (`sha1sum archivo.mrpack`) y `source.size`. Añade los cambios a `CHANGELOG.md`.
4. Haz commit y push a `main`. La GitHub Action regenera `index.json` y en unos minutos
   todos los launchers mostrarán **Actualizar** en ese modpack.

### Cómo actualiza el launcher

Al actualizar, el launcher **solo toca mods, resource packs y shaders** que vienen del modpack:
borra los que ya no están, descarga los nuevos y reemplaza los que cambiaron.
Las configuraciones (`config/`, `options.txt`, `servers.dat`, mundos, capturas…) del jugador
**no se sobrescriben**: los archivos de `overrides/` fuera de `mods/`, `resourcepacks/` y `shaderpacks/`
solo se copian si el jugador todavía no los tiene.

## Añadir un modpack nuevo

1. Crea `modpacks/<id>/` con `modpack.json`, `icon.png` y (opcional) `description.md`, `images/`.
2. Ejecuta `node scripts/build-index.mjs` para validar (la Action lo hará igualmente).
3. Commit + push.

## Servidores de la comunidad

La pestaña **Servidores → Comunidad** del launcher muestra los servidores de la carpeta `servidores/`
(una carpeta por servidor, el nombre = id). Para cada uno enseña si está en línea, los jugadores
conectados, la IP para copiar y un botón para jugar.

```jsonc
{
  "$schema": "../../schema/servidor.schema.json",
  "id": "la-linea-rota",                  // = nombre de la carpeta
  "name": "La Línea Rota",
  "summary": "Frase corta para la tarjeta.",
  "game": "minecraft",                    // minecraft | hytale
  "address": "linearota.mochos.xyz",      // se puede añadir el puerto: "mc.mochos.xyz:25566"
  "modpack": "la-linea-rota",             // opcional: modpack de Mochos necesario para entrar
  "query": "minecraft",                   // opcional: minecraft | hyquery | none (ver abajo)
  "queryPort": 25565,                     // opcional: puerto de la consulta si es otro
  "icon": "icon.png",                     // opcional: si falta se usa el del modpack
  "banner": "banner.png",                 // opcional: si falta se usa el del modpack
  "tags": ["Survival"],
  "featured": true,                       // aparece primero
  "hidden": false,                        // true = oculto en el launcher
  "links": { "discord": "https://discord.mochos.xyz" }
}
```

- **Minecraft**: el estado y los jugadores se consultan con el ping estándar de Minecraft (el mismo de
  la lista de servidores del juego). Si el servidor tiene `modpack`, el botón **Jugar** abre ese modpack
  y entra directamente al servidor; si el jugador no lo tiene, el botón lleva a instalarlo.
- **Hytale**: el launcher detecta si el *Hytale Launcher* está instalado; si lo está, **Jugar** lo abre
  y copia la IP; si no, **Descargar** lleva a hytale.com. Hytale no tiene una consulta de estado
  propia: el servidor necesita el plugin [HyQuery](https://github.com/Hyvote/hyquery) (UDP en el mismo
  puerto del juego) y `"query": "hyquery"`. Sin plugin (`"query": "none"`, el valor por defecto) no
  se muestran el estado ni los jugadores. Para ver los nombres de los conectados, activa
  `showPlayerList` en `mods/HyQuery/config.json`.

Después de añadir o cambiar un servidor, ejecuta `node scripts/build-index.mjs` (o deja que lo haga la Action).

## Contenido propio

Mods, resourcepacks y shaders de Mochos Studio que no se publican en Modrinth ni en CurseForge,
como **Mochos Cédula**. Cada uno va en su carpeta según el tipo:

| Tipo | Carpeta | Metadatos | Archivos |
|------|---------|-----------|----------|
| Mod | `mods/<id>/` | `mod.json` | `builds/<id>-<versión>-MC<Minecraft>-<loader><versión mínima del loader>.jar` |
| Resourcepack | `resourcepacks/<id>/` | `resourcepack.json` | `builds/<id>-<versión>.zip` |
| Shader | `shaderpacks/<id>/` | `shaderpack.json` | `builds/<id>-<versión>.zip` |

Los tres usan el esquema [`contenido.schema.json`](schema/contenido.schema.json). En `builds`, una
entrada por archivo, la versión más nueva arriba (se conservan las anteriores):

```jsonc
{
  "$schema": "../../schema/contenido.schema.json",
  "id": "mochoscedula",                   // = nombre de la carpeta (en los mods, el modId)
  "name": "Mochos Cédula",
  "summary": "Frase corta para las tarjetas y el aviso del launcher.",
  "description": "description.md",        // ficha de la pestaña «Mochos» (archivo .md o texto)
  "icon": "icon.png",
  "gallery": ["images/captura-1.png"],    // opcional
  "ogImage": "og-image.jpg",              // opcional: imagen al compartir en redes (1200×630); si falta, el icono
  "tags": ["Skins", "Servidores"],
  "authors": ["Mochos Studio"],
  "links": { "website": "https://mochos.xyz", "discord": "https://discord.mochos.xyz" },
  "featured": false,                      // aparece primero
  "hidden": false,                        // true = no sale en el índice
  "dev": false,                           // true = solo para las cuentas de desarrollo.json
  "offer": true,                          // solo mods: false = no sale en el aviso de la pestaña «Contenido»
  "builds": [
    {
      "file": "builds/mochoscedula-1.0.2-MC1.21.1-neoforge21.1.248.jar",
      "version": "1.0.2",
      "minecraft": ["1.21.1"],            // versiones de Minecraft compatibles
      "loader": { "type": "neoforge", "minVersion": "21.1.248" },  // solo mods: fabric | quilt | forge | neoforge
      "date": "2026-11-01",
      "changelog": "- Cambios de esta versión (markdown).",
      "dependencies": [                   // solo mods, opcional: ver «Dependencias»
        { "source": "modrinth", "project": "diorama-map", "version": "y4CUZz0J", "name": "Diorama 0.6.0" }
      ]
    }
  ]
}
```

`build-index.mjs` añade la URL, el `sha1` y el tamaño de cada archivo, y avisa si el nombre no
sigue el formato. En `index.json` salen en dos sitios:

- **`content`**: todo el contenido propio, con `kind` (`mod`, `resourcepack` o `shaderpack`), la
  descripción, la galería, las etiquetas, los enlaces, `updatedAt` (la fecha del build más nuevo) y
  cada build con su `date` y su `changelog`. Es lo que leerá la pestaña **Mochos** de *Agregar
  contenido* del launcher. Lo que está en desarrollo va en `dev.content`.
- **`mods`**: solo los mods publicados, con los campos de siempre. El launcher 1.5.2 o posterior
  muestra en la pestaña **Contenido** de un modpack sin el mod un aviso para instalarlo, si hay un
  jar compatible con su Minecraft, su loader y la versión del loader. No añadas campos aquí: los
  launchers ya instalados leen esta sección.

Si varios archivos son compatibles con una instancia, el launcher ofrece el de versión más alta.
Los modpacks de Quilt también aceptan los jars de Fabric.

El aviso de la pestaña **Contenido** ofrece un mod compatible que el modpack no tenga. Para mods
que no tiene sentido sugerir en cualquier modpack (como los **Diorama Addons**), pon `"offer": false`:
siguen en la pestaña **Mochos**, pero no salen en el aviso ni en la sección `mods` del índice.

### Dependencias

Cada build puede pedir mods de Modrinth o CurseForge en `dependencies`. Al instalarlo desde el
launcher (1.5.6 o posterior), también se instalan los que el jugador no tenga, igual que las
dependencias de Modrinth y CurseForge. Con el juego abierto no se instalan.

| Campo | Valor |
|---|---|
| `source` | `modrinth` o `curseforge` |
| `project` | Slug o id en Modrinth (`diorama-map`); id numérico en CurseForge |
| `version` | Opcional. Versión fija: id de la versión en Modrinth (el de la URL `…/version/<id>`) o del archivo en CurseForge. Sin ella, la última compatible con la instancia |
| `name` | Opcional. Nombre que muestra el launcher |

Fija la versión cuando el mod solo funciona con una concreta (Client Map solo con Diorama 0.6.0) y
cámbiala en el build que la actualice. Si el jugador ya tiene la dependencia en otra versión, no se
toca.

### Publicar una versión nueva de un mod propio

1. Copia el jar a `mods/<id>/builds/` y añade su entrada arriba de `builds` en `mod.json`.
2. `node scripts/build-index.mjs`, commit y push.
3. Los modpacks que **incluyen** el mod (Casi Vanilla trae Mochos Cédula en
   `overrides/mods/`) no se actualizan solos: saca una versión nueva del modpack con el jar nuevo
   (ver [la guía](modpacks/README.md)).

> **Ojo:** el repositorio es público, así que cualquiera puede descargar estos archivos desde aquí.
> No salen en Modrinth ni en CurseForge, pero no son privados.

## Modo desarrollo

Un modpack o servidor con `"dev": true` solo aparece en el launcher (1.4 o posterior) de las
cuentas de [`desarrollo.json`](desarrollo.json), con la etiqueta **«Desarrollo»**. Sirve para ver
cómo queda antes de publicarlo. No sale en el catálogo de la web ni en launchers anteriores:
`build-index.mjs` lo pone en la sección `dev` de `index.json`, que solo lee el launcher 1.4+. Su
página de la web sí se abre con el enlace (`mochos.xyz/launcher/modpacks/<id>`, el botón **Copiar
enlace** del launcher), con un aviso de que está en desarrollo y sin la descarga del archivo.

`desarrollo.json` no guarda nombres sino un hash de la cuenta (SHA-256 del UUID de Minecraft, o
del nombre en las cuentas de Discord), así que la lista no dice quién tiene acceso. Para añadir a
alguien:

```bash
node scripts/tester-hash.mjs lorspi             # cuenta de Microsoft: busca su UUID y escribe el hash
node scripts/tester-hash.mjs --discord lorspi   # cuenta de Discord: el nombre que reclamó en mochos.xyz
```

y pega el hash en `testers`. También se pueden agregar desde el panel de administración de mochos.xyz
(**/cuenta/admin → Permisos → Desarrolladores del launcher**) buscando una cuenta que ya exista, sin tocar
el repositorio: el launcher 1.12.3 o posterior junta esa lista (`mochos.xyz/api/desarrollo`, los mismos
hashes) con la de este archivo. Valen **cuentas de Microsoft** y **de Discord** (launcher 1.5 o
posterior). Con Discord, el launcher comprueba con la sesión de mochos.xyz de esa cuenta que el
nombre lo reclamó esa cuenta de Discord: si otra persona se queda con el nombre, pasa a tener el
acceso, así que quita el hash si alguien suelta su nombre. Una cuenta offline nunca vale: puede
ponerse cualquier nombre.

> **Ojo:** el repositorio es público. El modpack en desarrollo (su `modpack.json`, imágenes y
> Release) se puede leer aquí; el modo desarrollo solo evita que aparezca en el launcher y en la
> web. Y quien sospeche de una cuenta concreta puede calcular su hash y ver si está en la lista.

- Para **publicarlo**, quita `"dev": true` (o ponlo en `false`). El id no cambia, así que quien lo
  instaló en desarrollo sigue con la misma instancia.
- Si **pasas a desarrollo** un modpack que ya era público, quien lo tenga instalado lo conserva y
  sigue recibiendo actualizaciones en el launcher 1.4+, pero deja de verlo en el catálogo. En los
  launchers anteriores se desvincula (como al retirarlo); al abrir el launcher 1.4+ le aparece
  **Actualizar** para volver a vincularlo.
- Un servidor público no puede usar un modpack en desarrollo (`build-index.mjs` da error): pon
  también `"dev": true` en el servidor.
