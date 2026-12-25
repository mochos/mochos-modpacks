**Mochos Anuncios** es un addon de [Mochos Esenciales](https://mochos.xyz) con el tablón de anuncios de tu servidor, con imagen y texto con formato. Añade la pestaña **Anuncios**: los jugadores compran anuncios para vender, buscar compañeros o invitar a su tienda, y todos los ven en el tablón… también en el mundo, en un tablón que el admin coloca donde quiera.

### Características

- **El tablón:** todos los anuncios publicados, los **destacados** primero (en dorado) y luego los más nuevos. Cada anuncio muestra su icono, título, autor, tiempo restante y texto. Con buscador.
- **Publicar:** título y texto de varias líneas **con formato** (`**negrita**`, `*cursiva*`, `~~tachado~~` y colores `&a`, `&#FF8800`…, con la ayuda debajo del texto), **icono opcional** (cualquier item de Minecraft, buscado por nombre) y **duración** (de horas a semanas). Una vista previa muestra cómo quedará, con el precio de cada opción y el total en Ceitiles.
- **Imagen:** súbela **desde tu PC** (PNG, JPG, GIF o BMP) o **desde una URL**. Con título o texto, la imagen sale a la izquierda y la información a la derecha; sin ellos, el anuncio es **solo la imagen**. También en los tablones del mundo. El servidor la reduce a los límites del admin y la reparte a los jugadores.
- **Encuestas:** añade a tu anuncio una encuesta de 2 a 8 respuestas, de una o varias opciones, que se cierra con el anuncio o cuando elijas (de 1 hora a 7 días). Puede ser **anónima** y mostrar los resultados solo después de votar; cada jugador puede cambiar su voto y el autor y los admins ven quién votó. También se vota en los tablones del mundo.
- **Destacado:** sale arriba del todo y resaltado; hay pocos sitios y cuesta más por hora.
- **Aviso a todos:** al publicarse, todos los jugadores conectados reciben una notificación con tu anuncio (extra de pago).
- **Botón de viaje:** guarda tu ubicación; quien lea el anuncio pulsa el botón y viaja allí con el precio y la espera de los viajes del servidor. Cuenta las visitas (extra de pago).
- **Vencimiento:** cuando un anuncio vence, su autor recibe un aviso (también si estaba desconectado) y el anuncio queda en «Mis anuncios» como **no publicado**, listo para renovarlo.
- **Editar y renovar:** cambia un anuncio publicado o no publicado. El precio se recalcula: si subes características pagas la diferencia y si las bajas se te devuelve lo que corresponde. Al **borrar** uno publicado se devuelve el tiempo que no se usó.
- **Anuncios del servidor:** los admins publican gratis, sin límites y hasta sin vencimiento, con un autor personalizado («📢 Equipo de eventos») o sin autor.
- **Aprobación:** el admin puede pedir que los anuncios nuevos esperen su revisión en «Por aprobar», o solo los que traen una **imagen nueva**. Si los rechaza (con motivo opcional), se devuelve el dinero.

### Texto enriquecido

Con Ember's Text API o Inline y el texto enriquecido de Mochos Esenciales encendido, el título, el texto y el botón de viaje aceptan efectos: `<rainbow>Mercado nocturno</rainbow>`, `Hoy <wave>todo a mitad de precio</wave> [item:emerald]`. El servidor solo guarda los efectos que el admin abrió a los jugadores. En el tablón del mundo se ven los efectos pero no los objetos dentro del texto.

### El tablón en el mundo

En creativo, en **Bloques funcionales**, está el bloque **Tablón de anuncios**. Ponlo en una pared, en el suelo o en el techo y muestra los anuncios en el mundo, con páginas que pasan solas. Se puede hacer clic derecho en cualquier parte del tablón (el que apuntas se marca con un borde blanco): los jugadores abren la pestaña Anuncios y un admin en creativo abre su editor, con los cambios en vivo:

- tamaño (hasta 12 × 8 bloques), posición, giro e inclinación;
- opacidad del fondo, brillo, tema oscuro o claro, borde (sin borde, sólido, doble, redondeado o resplandor) y color;
- título, tamaño del texto, segundos por página, todos los anuncios o solo los destacados, visible por las dos caras y ocultar el bloque.

### Para el administrador

En **Administración → Anuncios**: activar o desactivar la publicación, la aprobación previa, el **precio por hora** (normal y destacado), el precio de cada extra, la **duración mínima y máxima**, los días que se guardan los vencidos, los **anuncios por jugador**, los **anuncios en el tablón** y los **destacados a la vez**. Para las **imágenes**: permitirlas a los jugadores, su aprobación, su **precio** (se paga una vez, como el botón de viaje), el **tamaño máximo en pantalla** (un anuncio solo de imagen nunca ocupa más de la mitad de un tablón del mundo), la resolución máxima guardada y el peso máximo del archivo. Los admins pueden borrar cualquier anuncio (el autor recibe un aviso). Con la economía apagada, publicar es gratis.

Los ajustes se guardan, cargan y comparten como JSON desde **Administración → Configuraciones** de Mochos Esenciales.

### Instalación

| Dónde | ¿Necesario? |
|---|---|
| Servidor | **Obligatorio** |
| Cliente | **Obligatorio** |

Requiere **Mochos Esenciales 0.42.0 o posterior**: al instalar el addon desde el launcher también se instala, si no lo tienes. Minecraft **1.21.1** y **NeoForge 21.1.265 o superior**, o **Fabric Loader 0.19.5 o superior** (con Mochos Esenciales 0.44.1.2 o posterior para Fabric).

### Otros addons de Mochos Esenciales

- **Mochos Tablist:** diseña la lista de jugadores del servidor.
- **Mochos Acciones Rápidas:** rueda de acciones con una tecla.
- **Mochos Trabajos:** trabajos con niveles, pago en Ceitiles y misiones diarias.
- **Mochos Apariencia:** sube tus skins SD y HD y elige la que llevas.
- **Mochos Tareas:** listas de tareas para tus grupos de amigos.
- **Mochos Tiempo:** límite de tiempo de juego por día.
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
- **Mochos Botines:** cofres de botín con llaves, premios y animaciones de apertura.
