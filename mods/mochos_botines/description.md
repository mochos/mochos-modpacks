**Mochos Botines** es un addon de [Mochos Esenciales](https://mochos.xyz) con **cofres de botín para tu servidor, sin escribir ni una línea**. Los admins colocan cofres que se abren con llaves y dan premios con una animación, todo configurado desde una ventana del juego.

### Los cofres

- **Tipos de cofre** con su aspecto: un **bloque del juego** (cofre, barril…) o un **modelo de Blockbench** subido desde tu ordenador (con texturas animadas), del tamaño que quieras.
- **Llaves** propias teñidas del color que elijas, o cualquier objeto como llave, con nombre, descripción y brillo. Valen en la mano o en cualquier lugar del inventario.
- **Premios** con peso y **rareza** (común, poco común, raro, épico, legendario): objetos (también los de Mochos Forja, con todos sus datos), dinero, niveles de experiencia o comandos. Uno o varios por apertura.
- **Partículas** alrededor del cofre y al dar el premio, **títulos flotantes** de varias líneas con colores (y texto enriquecido) y **mensaje público** cuando alguien saca algo épico o legendario.
- **Vista previa:** clic izquierdo para ver qué puede salir y con qué probabilidad.
- **Cofres de un solo uso por jugador**, sin llave: repártelos por el mapa; cada jugador abre cada uno una vez y después lo ve **abierto** (solo él).

### Animaciones de apertura

**Ruleta**, **ruleta vertical**, **rueda**, **cartas** (el jugador elige una carta boca abajo), **revelar** (el cofre tiembla y el premio sube con el brillo de su rareza) o **sin animación**. El premio lo decide el servidor antes de empezar: si cierras la pantalla, te desconectas o el servidor se reinicia, lo recibes igual, y nunca dos veces.

### Botín de bienvenida

Apagado por defecto. Al encenderlo, cada jugador que entra y no lo ha recibido lo tiene **en la mano**; con **clic derecho** le da todo el **kit de bienvenida** (de ejemplo: herramientas de piedra, comida, antorchas, una cama, troncos y monedas). Va ligado a ese jugador. En la administración editas el kit y sus mensajes, ves **a quién se le entregó y si lo abrió**, y lo **reinicias** para dárselo otra vez.

### Para el administrador

**Administración → Botines**: crea tipos de cofre, edítalos con una **vista previa en vivo** del cofre, su título y su llave, añade premios con el objeto de tu mano, sube modelos, **toma el cofre** para colocarlo con la mano, **toma llaves** y **prueba la apertura**.

| Comando | Qué hace |
|---|---|
| `/botines llave dar <jugadores> <tipo> [cantidad]` | Da llaves (también `quitar`) |
| `/botines abrir <jugadores> <tipo>` | Abre un cofre para ellos, sin llave (premios de eventos) |
| `/botines cofre dar <tipo>` | Te da el cofre para colocarlo |
| `/botines reiniciar <jugador> [posición]` | Deja que vuelva a abrir los cofres de un uso (todos o el de esa posición) |
| `/botines bienvenida reiniciar <jugador>` | Le da otra vez el botín de bienvenida |
| `/botines recargar` | Vuelve a leer los archivos |

Permiso `mochos_botines.comandos` (Mochos Permisos o LuckPerms; operadores de nivel 2 por defecto). Placeholder `{llaves_<tipo>}` con las llaves de cada jugador.

### Paquetes de contenido

Los tipos de cofre viajan en los **paquetes de contenido** de Mochos Esenciales con sus modelos. El paquete de ejemplo **Botines de ejemplo** trae cuatro cofres (Común, Raro, Épico y Legendario, cada uno con su modelo, su llave y su animación) y el **Cofre del explorador** de un solo uso.

### Instalación

| Dónde | ¿Necesario? |
|---|---|
| Servidor | **Obligatorio** (guarda los cofres y decide los premios) |
| Cliente | **Obligatorio** (animaciones, modelos y editor) |

Requiere **Mochos Esenciales 0.42.0 o posterior**: al instalar el addon desde el launcher también se instala, si no lo tienes. Minecraft **1.21.1** y **NeoForge 21.1.265 o superior**, o **Fabric Loader 0.19.5 o superior** (con Mochos Esenciales 0.44.1.3 o posterior para Fabric).

- Configuración: `config/mochos_botines/` (un archivo por tipo en `cofres/`, el kit en `bienvenida.json`, los modelos en `modelos/`).
- Quién abrió cada cofre de un uso y los premios pendientes: `<mundo>/data/mochos_botines.dat`.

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
- **Mochos Carteles:** carteles con texto, imágenes y modelos en el mundo.
- **Mochos Scripts:** scripts en español para comandos, eventos y menús, con editor de bloques.
- **Mochos Constructor:** WorldEdit sin comandos, con vista previa de esquemas.
- **Mochos Permisos:** permisos, grupos y prefijos con chips.
