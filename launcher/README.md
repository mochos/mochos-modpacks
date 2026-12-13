# Ajustes del launcher desde el repositorio

Lo que hay en esta carpeta cambia el **Mochos Launcher sin sacar una versión nueva**: el launcher lo lee del
`index.json` que ya descarga al abrirse. Por ahora, el **botón de donación**.

> Funciona desde el **Mochos Launcher 1.10.0**. Los anteriores ignoran esta carpeta y siguen con su botón de siempre.

## Botón de donación (`donacion.json`)

El launcher lo muestra en dos sitios:

- **Barra lateral**, abajo, encima de la cuenta: un icono y dos líneas (`barra.titulo` arriba, pequeña, y `barra.boton` abajo, destacada).
- **Acerca de**, en «Créditos»: un botón con el icono y `acercaDe.boton`.

```jsonc
{
  "$schema": "../schema/donacion.schema.json",
  "url": "https://mochos.xyz/donar",        // adónde lleva el botón (siempre https://)
  "icono": "cafe",                          // ver «Iconos»
  "barra": {
    "titulo": "¿Te gusta mi launcher?",     // hasta 40 caracteres
    "boton": "Invítame a un café"           // hasta 40 caracteres
  },
  "acercaDe": {
    "boton": "Invítame a un café"           // hasta 40 caracteres
  }
}
```

Todos los campos menos `url` son opcionales: si falta alguno, el launcher usa el de fábrica (los mismos textos
de arriba y el café).

### Iconos

| Valor | Icono |
|---|---|
| `cafe` | taza de café (el de siempre) |
| `dinero` | billete |
| `tarjeta` | tarjeta bancaria |
| `corazon` | corazón |
| `pulgar` | pulgar arriba |

O una **imagen propia**: súbela a `launcher/iconos/` y pon su ruta, por ejemplo `"icono": "iconos/taza-mochos.png"`.

- PNG, JPG, GIF o WebP, **cuadrada** (se ve a 18×18 px y a 16×16 px; mejor 64×64 o 128×128) y de **512 KB** como mucho.
- Mejor con **fondo transparente**: va sobre el fondo oscuro del launcher, sin recolorear.
- Para **cambiarla**, reemplaza el archivo (mismo nombre o uno nuevo) y haz push: el índice añade a la URL una huella
  del archivo (`?v=…`), así que el launcher sabe que cambió y la vuelve a descargar.

## Cómo se publica un cambio

1. Edita `launcher/donacion.json` (y, si usas imagen propia, súbela a `launcher/iconos/`).
2. Opcional, para comprobarlo antes: `node scripts/build-index.mjs`. Si algo está mal (una URL sin https, un icono
   que no existe, un texto demasiado largo) lo dice y no genera el índice.
3. Haz commit y push a `main`. La GitHub Action **Generar índice** valida y regenera `index.json` sola.

## Cuándo lo ve cada jugador

- El launcher descarga el índice **al abrirse** (y al recargar los modpacks). El botón cambia en ese momento.
- `raw.githubusercontent.com` puede tardar **hasta 5 minutos** en servir el índice nuevo después del push.
- Queda **guardado en caché** en el equipo: sin conexión, el launcher usa lo último que descargó. La imagen propia
  también se guarda en la caché de imágenes del launcher después de la primera descarga.
- Si el índice no se puede leer y no hay nada en caché (primera vez sin internet), se ven los valores de fábrica.
