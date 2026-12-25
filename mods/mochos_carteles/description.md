**Mochos Carteles** es un addon de [Mochos Esenciales](https://mochos.xyz) para poner información en el mundo para tus jugadores. Los administradores colocan carteles de texto, imágenes y modelos en paredes o flotando, que además pueden ejecutar un comando, abrir una ventana o un enlace al hacer clic.

### Qué muestra

- **Texto con Markdown:** títulos, negrita, cursiva, listas, casillas, citas, código, tablas e imágenes de enlaces. Alineación, tamaño, color, sombra y un alto que se ajusta solo. Con o **sin fondo ni borde**, para textos flotantes. Con el texto enriquecido de Mochos Esenciales, también **efectos animados** (`<rainbow>`, `<wave>`, degradados…).
- **Imágenes:** súbelas desde tu ordenador (PNG, JPG, GIF o BMP) o usa un enlace web. Enteras, rellenando el marco o estiradas. Los **GIF y APNG animados** se mueven, a la velocidad que elijas.
- **Vídeos MP4** (H.264, sin sonido) en bucle, con los límites de tamaño, duración y resolución que ponga el admin.
- **Modelos:** cualquier objeto o bloque de Minecraft, criaturas, o tus proyectos de **Blockbench** (`.bbmodel`, cubos y mallas con sus grupos y rotaciones), sin paquete de recursos. Las **texturas animadas** y las **animaciones** se reproducen como en Blockbench, a la velocidad que elijas.
- **Criaturas animadas:** quieta, caminando, corriendo, atacando, nadando, saltando, durmiendo, agachada o sentada, con velocidad, pausa y repeticiones (también con EMF y Fresh Animations).

### Cómo se ve

- **Estático, girando solo o mirando a cada jugador** (también en vertical), y opción de flotar arriba y abajo.
- **Bordes:** línea, doble, redondeado, discontinuo, esquinas o brillo, con color y grosor; fondo con color y opacidad, brillo propio y visible por las dos caras.
- Tamaño, posición, giro e inclinación libres: en la pared, en el suelo, en el techo o lejos del bloque, que se puede ocultar.

### Al hacer clic

- **Ejecutar un comando**, como el jugador o como el servidor (`{player}`, `{uuid}`).
- **Abrir una ventana** de Mochos Esenciales o de cualquier addon (viajes, tienda, misiones…).
- **Abrir un enlace web** (con la confirmación de Minecraft).

El servidor vuelve a comprobar cada clic. Bajo la cruz se ve lo que hace el cartel, con un texto que puedes cambiar.

### Para el administrador

Consigue el bloque **Cartel** en el inventario creativo (bloques funcionales u operador), colócalo y haz **clic derecho en creativo**: el editor se abre a un lado y el cartel cambia en vivo, con vista previa del Markdown. Agáchate y haz clic para probar su acción. En **Administración → Carteles** subes imágenes, vídeos y modelos y borras los que ya no uses, y pones los límites de los vídeos; cada jugador los descarga del servidor cuando ve un cartel que los usa. Solo los admins colocan y editan carteles.

### Instalación

| Dónde | ¿Necesario? |
|---|---|
| Servidor | **Obligatorio** |
| Cliente | **Obligatorio** |

Requiere **Mochos Esenciales 0.42.0 o posterior**: al instalar el addon desde el launcher también se instala, si no lo tienes. Minecraft **1.21.1** y **NeoForge 21.1.265 o superior**, o **Fabric Loader 0.19.5 o superior** (con Mochos Esenciales 0.44.1.2 o posterior para Fabric).

Los carteles se guardan con el mundo, y los archivos subidos en `<mundo>/mochos_carteles/media`. Ajustes del servidor: `config/mochos_carteles/ajustes.json`.

### Otros addons de Mochos Esenciales

- **Mochos Tablist:** diseña la lista de jugadores del servidor.
- **Mochos Acciones Rápidas:** rueda de acciones con una tecla.
- **Mochos Trabajos:** trabajos con niveles, pago en Ceitiles y misiones diarias.
- **Mochos Apariencia:** sube tus skins SD y HD y elige la que llevas.
- **Mochos Tareas:** listas de tareas para tus grupos de amigos.
- **Mochos Tiempo:** límite de tiempo de juego por día.
- **Mochos Anuncios:** tablón de anuncios de los jugadores.
- **Mochos Misiones:** una campaña de misiones hasta el Dragón del End.
- **Mochos Recursos:** paquetes de recursos del servidor desde el juego.
- **Mochos Forja:** editor de items para administradores.
- **Mochos NPCs:** comerciantes, banqueros y editor de entidades.
- **Mochos Ranking:** rankings de jugadores, con tablones y podios en el mundo.
- **Mochos Mapa Web:** el mapa del servidor en el navegador.
- **Mochos Scripts:** scripts en español para comandos, eventos y menús, con editor de bloques.
- **Mochos Constructor:** WorldEdit sin comandos, con vista previa de esquemas.
- **Mochos Permisos:** permisos, grupos y prefijos con chips.
- **Mochos Botines:** cofres de botín con llaves, premios y animaciones de apertura.
