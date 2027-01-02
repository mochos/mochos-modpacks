**Mochos Esenciales** hace con pantallas de verdad todo lo que otros mods de esenciales hacen con comandos: jugadores, grupos de amigos, lugares y warps, terrenos protegidos, una economía con monedas, banco y tienda, un chat nuevo, páginas de ayuda y un panel de administración completo, todo a un clic de tu inventario.

Abre el inventario y aparece una columna de pestañas a la izquierda. Todas las pantallas se adaptan a cualquier tamaño de ventana y escala de GUI. Pensado para servidores, pero también funciona en un jugador.

### Requisitos

- **[Diorama](https://modrinth.com/mod/diorama-map)** 0.6.0 o posterior (cliente, opcional), para la pestaña **Mapa**. En NeoForge, el launcher de Mochos instala Diorama 0.17.0 junto con el mod.

> **No uses Diorama Addons: Claims ni Client Map con este mod:** los terrenos y el mapa ya vienen incluidos. Si los tenías, quítalos; tus terrenos y su configuración se conservan, y los grupos de mapa pasan a ser grupos de amigos.

### Pestañas

- **Inventario:** el inventario de siempre, con las pestañas al lado y **tus estadísticas** a la izquierda (dinero, tiempo de juego, muertes, lugares, terrenos…).
- **Mapa:** abre el mapa de [Diorama](https://modrinth.com/mod/diorama-map) con las pestañas encima. El mapa muestra los terrenos, lo que exploraron los demás, los **waypoints compartidos** y a los **jugadores lejanos** de tus grupos. En Configuración eliges si ver los terrenos en el mapa y en el minimapa, y si compartir tu ubicación y lo que exploras. Al usar la herramienta de dibujo, las pestañas se ocultan para no tapar sus herramientas. Cada waypoint se puede dejar **privado**, hacer **público** o compartir con **uno de tus grupos** desde su propia pantalla.
- **Terrenos:** reclama y protege chunks desde un mapa del terreno real: clic o arrastrar para reclamar o liberar, varios terrenos con nombre, amigos (también **grupos de amigos** enteros) con plantillas y permisos uno a uno, permisos públicos, **notificaciones de bienvenida y despedida** con formato y una **alarma de visitantes** para el dueño y los miembros. Con la **niebla de guerra**, quien no es de tu terreno lo ve tapado por nubes oscuras en el mapa de Diorama y en el mapa web. Con la **llave de terreno** das permisos públicos a un bloque concreto (un botón, un cofre, un cultivo) y ves resaltados los que ya los tienen. Las **escrituras de terreno**, creadas por los admins, suben para siempre los chunks o terrenos de quien las usa (también solo para un jugador). Un admin puede convertir cualquier terreno en **claim del servidor**: sin dueño, en morado, lo gestiona cualquier admin y no cuenta para los límites. En ellos, las **reglas de zona** deciden qué se puede hacer dentro: sin monstruos, sin entrar, sin daño ni hambre, modo de juego obligatorio, comandos bloqueados, vuelo, hora y clima propios, música y más, con jugadores y grupos exentos. Tecla **G** o `/claims menu`.
- **Jugadores:** conectados, buscador y orden por cercanía o alfabético. Chat directo, solicitudes de viaje e invitaciones a grupos. **Bloquea** los mensajes directos o las solicitudes de viaje de quien quieras. **Grupos de amigos**: crear, invitar, expulsar, renombrar, elegir color, salir y activar o desactivar el **PvP entre los miembros**. Una **brújula** arriba de la pantalla muestra a los miembros de tus grupos con su cabeza, nombre y distancia.
- **Viajes:** warps del servidor (con nombre, descripción e icono opcionales: un ítem, un objeto de Mochos Forja o una imagen de tu equipo o de la web; el admin las trae a donde está con «Mover aquí») y tus lugares (nombre, mundo y coordenadas), que puedes **compartir** como públicos o con cada uno de tus grupos. Debajo de «Mis lugares» salen los lugares de tus grupos y los públicos, con un buscador que filtra todos. Clic o botón para viajar; mover, renombrar y eliminar en un desplegable. Precio y espera por tipo de viaje. Se viaja por **portales**: se abre uno delante de ti y otro a la vez en el destino, lo cruzas y puedes volver por el de llegada mientras siga abierto; también se ven con shaders (el admin puede volver al teletransporte clásico). Los portales pueden tener **forma** de rectángulo, círculo, óvalo, grieta, rombo, arco o hexágono, cada una con su animación. El portal se abre siempre a 2 bloques delante, y si ahí hay bloques, lava o una caída alta no se abre y te dice por qué. Criaturas, objetos y monturas también los cruzan: tu caballo cruza contigo y las criaturas atadas te siguen. Los admins también pueden colocar **portales permanentes** a un warp, un lugar o unas coordenadas, con ida y vuelta, o a un **lugar aleatorio seguro (RTP)** entre dos distancias; de pie, en el suelo o en el techo, con precio y espera propios.
- **Economía:** banco (consignar, retirar, transferir con sugerencias de jugadores, ranura para consignar y casillas para **agrupar o separar monedas**), tienda con buscador por objeto o vendedor, el precio en cada botón (comprar en dorado, vender en verde) y desplazamiento con la rueda desde cualquier parte de la ventana, vender tus objetos y **Mi tienda**: tus anuncios con su propio inventario de stock y el **historial de ventas**. El admin lleva una **tienda del servidor** con stock infinito que también puede comprar a los jugadores.
- **Ayuda:** páginas escritas por el admin en **Markdown**, agrupadas en **categorías desplegables**: títulos, negrita, cursiva, tachado, código, listas (anidadas y de tareas), citas, tablas, enlaces e imágenes desde URL o **subidas desde tu PC** (PNG, JPG, GIF) con el ancho que quieras (`{width=120}`). Muestra **objetos**, **criaturas que giran** (arrástralas) y **recetas** con la interfaz de la mesa de trabajo, los hornos, el cortapiedras o la herrería: las reales del servidor o dibujadas a mano. **Enlaces a otras páginas** (`[las reglas](pagina:02-servidor/01-reglas)`) y **botones** como los de los diálogos de los NPCs, hacia otra página o una web. Editor en el juego con vista previa y un botón **Insertar…** que lo hace todo con clics (también los enlaces, eligiendo la página de una lista). El paquete de contenido **Guía del servidor** trae la **Guía de Mochos**: una página por cada tema del mod y de cada addon, con las recetas reales, lista para tus jugadores.
- **Configuración:** páginas en una barra a la izquierda (privacidad, sonidos, chat, mapa, interfaz, brújula y una por cada addon), sin listas largas: quién puede pedirte viajes, escribirte o invitarte (todos, solo amigos o nadie), aceptar solo los viajes de amigos, ocultar tu distancia, avisos de pagos, sonido y volumen de cada chat, notificaciones, el aspecto del chat (hora, líneas, ancho, opacidad y duración), cerrar el chat al enviar un mensaje o un comando, tu dinero junto a la barra rápida, tus estadísticas junto al inventario, las opciones del **mapa** y de la **brújula**, **qué pestañas ves** en la barra (las ocultas siguen funcionando desde NPCs, teclas o comandos) y, con **Simple Voice Chat**, sus opciones principales y botones para sus grupos y el volumen de cada jugador. Las opciones con varios valores se eligen en una **lista desplegable** y los números se pueden **escribir** con un clic.
- **Administración** (operadores, o quien tenga el permiso `mochos_esenciales.admin`): activar o desactivar cada módulo (también Terrenos y Mapa), precios y esperas de viajes, lugares por jugador, límites de terrenos (chunks, terrenos y amigos), dinero inicial, comisión de la tienda, límites del chat e historial de mensajes directos; **difusión** de anuncios (en el chat, como título o como notificación, para todos o algunos jugadores, al momento o cada N minutos); **textos** del servidor (mensajes de entrada, salida y bienvenida, nombre de la moneda); **orden de las pestañas**; **Configuraciones** para guardar en JSON, cargar, copiar, pegar y limpiar la tienda del servidor, la configuración general y los apartados de los addons (con una **tienda de ejemplo** de 58 anuncios lista para cargar); dificultad, PvP, MOTD y reglas del juego; porcentaje de jugadores durmiendo para pasar la noche, con un amanecer animado; baneos (también temporales) y lista blanca. Por jugador, también los **desconectados**: estadísticas (con dinero), ver y editar su inventario (con la armadura, la mano secundaria y, con **Curios API**, sus ranuras de Curios) y su cofre de ender, ir o traer, curar, modo de juego, silenciar en el chat global, expulsar, banear, sumar o fijar dinero y **su propia configuración** de viajes y terrenos (precios, esperas, lugares y límites distintos a los del servidor). Un **modo admin global** que se enciende y apaga con un switch, para ver el servidor como un jugador normal. Todo ordenado en una **barra lateral por grupos** (los addons, en su propio grupo), con un **buscador de ajustes** que encuentra cualquier opción en todas las secciones, una marca en los valores cambiados con un botón para volver al de por defecto, y **Exportar / Importar en JSON** cada sección (viajes, terrenos, economía, chat, textos, reglas del servidor…) para llevar la configuración a otro servidor.

### Antitrampas (opcional)

Un módulo **apagado por defecto** que revisa qué mods y paquetes de recursos usa cada jugador. Trae una lista de trampas conocidas (Wurst, Meteor, LiquidBounce, XRay…), a la que el admin añade las suyas, y puede **no dejar entrar** a quien las lleve hasta que las quite. Lo dudoso (un nombre sospechoso, un paquete que vuelve invisible la piedra, quien va directo a las menas ocultas) llega como **aviso** para que el admin decida. Guarda un **registro** con quién y por qué, y permite **dar permiso** a jugadores concretos.

Es un filtro, no una garantía: una trampa hecha para esconderse puede mentir. Solo se leen los nombres y versiones de los mods y paquetes, y se avisa al jugador al entrar.

### Paquetes de contenido

Instala de una vez aventuras, herramientas y mecánicas hechas con los mods de Mochos: un solo `.zip` con objetos, modelos y recetas de Mochos Forja, scripts, NPC, árboles de misiones, trabajos, **páginas de ayuda** y datapacks, desde **Administración → Paquetes de contenido**. Antes de instalar ves qué trae, qué reemplaza de lo tuyo (y puedes conservarlo) y si falta algún mod; los NPC aparecen delante de ti y los objetos muestran su modelo desde la mesa de crafteo. Desinstalar devuelve lo que había. El **Repositorio de Mochos** lista los paquetes publicados en mochos.xyz para instalarlos o **actualizarlos** con un clic, y un botón abre su página en la web. ¿Hiciste algo genial? **Crea tu propio paquete**: eliges qué compartir, el mod añade lo que eso necesita y genera un `LEEME.txt` con los mods y las instrucciones. Los paquetes pueden ser **para otros mods** (trabajos de The Aether, por ejemplo): ese mod se añade solo a los requisitos y, si falta en un servidor, el resumen avisa de lo que no hará nada hasta instalarlo.

### Texto enriquecido (opcional)

¿Tienes [Ember's Text API](https://www.curseforge.com/minecraft/mc-mods/embers-text-api) o [Inline](https://www.curseforge.com/minecraft/mc-mods/inline)? Las páginas de ayuda, los anuncios, los mensajes del admin, el chat y las misiones aceptan sus **efectos animados** (`<rainbow>`, `<wave>`, `<shake>`, `<neon>`…) y sus **gráficos dentro del texto** (`[item:diamond]`, `[entity:fox]`), mezclados con el Markdown. También en los **mensajes, títulos y barras de acción** que envían los comandos y los scripts, y en los **nombres sobre las entidades**: `/tellraw @a "<rainbow>¡Evento en el spawn!</rainbow> [item:diamond]"` sale en arcoíris con el diamante dibujado. Ninguno es obligatorio: se enciende en **Administración → Chat** y, sin el mod, las etiquetas se quitan. Los jugadores solo usan los efectos que abras tú (el servidor quita el resto) y el permiso `mochos_esenciales.rich_text` lo permite todo. En el editor de ayuda, **Insertar → Texto enriquecido**. Los **nombres y descripciones de los objetos** y los nombres de **hogares, warps y terrenos** también aceptan efectos, y cada jugador puede apagar las animaciones en sus Ajustes.

### Permisos, prefijos y sufijos

Mochos Esenciales usa la API de permisos del cargador: el permiso `mochos_esenciales.admin` decide quién administra. Sin gestor de permisos son los operadores, como siempre; con **[LuckPerms](https://luckperms.net/)** o el addon **Mochos Permisos** se puede dar a un grupo sin hacerlo operador.

Cada jugador puede llevar un **prefijo y un sufijo** (de Mochos Permisos o de la meta prefix/suffix de LuckPerms) hechos de texto con colores `&`, **chips** diseñados (`{chip:admin}`) e iconos de objetos (`{icono:diamond}`). Se ven en el chat (se puede apagar en Administración → Chat), en la lista de jugadores y en el nametag de Mochos Tablist, y pueden llevar **variables** del jugador como `{muertes}`, `{dinero}`, `{logros}`, `{misiones}`, `{misiones%}`, `{tiempo_jugado}`, `{mkills}`, `{pkills}` y `{grupo}`.

### Datos de los jugadores

Los administradores gestionan también a los jugadores **desconectados** (la lista muestra si cada uno es premium o no premium). La ventana **Datos** lista, mod por mod, todo lo que el servidor guarda de un jugador: inventario, cofre de ender, experiencia, logros, estadísticas, posición, banco, casas, grupos, terrenos y los datos de cada addon. Lo marcado se puede **transferir** a otro jugador o **borrar**, y antes de cada cambio se guarda un **respaldo** que se puede restaurar. Para servidores que pasaron de modo online a offline (o al revés), la **migración por nombre** pasa los datos de la UUID antigua a la nueva, de un jugador o de todos a la vez.

### Un chat nuevo

Sustituye al chat de vanilla (**T**) y ocupa solo la esquina inferior izquierda. Pestañas **Global, Grupos y Directos** con sus no leídos, más una pestaña con una **campana** solo para las notificaciones y anuncios del juego, del mod y de los addons (Global queda para conversar), y cada mensaje marcado con un chip de color de su canal: al pasar el ratón cada una despliega sus conversaciones. Los administradores pueden crear **salas** debajo de Global (una por idioma, una para el staff…), cada una con su color y abierta a todos, solo para el staff, con permiso (`mochos.chat.<sala>`) o para una lista de jugadores. Los directos se quitan de la lista sin perder el historial, que guarda el servidor. Mensajes con formato Markdown y enlaces clicables (al pasar el ratón se ven sus textos emergentes, como la descripción de los logros), notificaciones emergentes y sonido por tipo de chat. Las solicitudes de viaje y las invitaciones a grupos llegan al chat directo con botones **Aceptar / Rechazar**. **Tab** cambia de conversación. Al dormir se abre este chat con el botón «Salir de la cama». Los **comandos** se escriben en el mismo chat (también con la tecla `/`), con el autocompletado y las sugerencias de vanilla. Los **personajes** de los scripts y los paquetes de contenido (un NPC, una maestra…) también escriben por **Directos**, con un objeto como cara; sus conversaciones son de solo lectura.

### El Ceitil, una moneda de verdad

| Objeto | Valor |
|---|---:|
| Ceitil | 1 |
| Pila de ceitiles | 10 |
| Bolsa de ceitiles | 100 |
| Caja de ceitiles | 1000 |

El efectivo son objetos; el banco guarda tu saldo. Al retirar recibes las mínimas monedas y al pagar te dan el cambio. En la mesa de trabajo (y en el crafter), 10 o más monedas iguales se **juntan** en una de la siguiente y una casilla con 1 a 9 monedas se **separa** en 10 de la anterior; el conversor del banco agrupa y separa las que quieras. Agachado, las pilas y las bolsas se **colocan en el suelo**, y la caja es un bloque de madera: rotas sin toque de seda, sueltan su valor en monedas surtidas. El nombre de la moneda se puede cambiar.

### Textos con formato

Anuncios, mensajes de entrada y salida y notificaciones de terrenos aceptan Markdown y colores de Minecraft (`&a`, `&6`, `&#FF8800`…), con vista previa y variables como `{player}` o `{online}`.

### Comandos rápidos

| Comando | Qué hace |
|---|---|
| `/home [nombre]` · `/sethome [nombre]` · `/delhome <nombre>` | Tus lugares |
| `/warp <nombre>` | Viajar a un warp del servidor |
| `/tpa <jugador>` | Pedir viajar hasta un jugador |
| `/balance` · `/pay <jugador> <cantidad>` | Dinero |
| `/claim` · `/unclaim` · `/claims menu` | Reclamar o liberar el chunk donde estás, abrir la pantalla de terrenos |
| `/claims admin deed give\|template\|bonus` | Admin (también desde la consola): dar escrituras de terreno o de una plantilla, y ver o cambiar lo ganado por un jugador |
| `/eco give\|take\|set <jugador> <cantidad>` | Admin: cambiar el dinero de un jugador |
| `/heal` · `/feed` · `/repair` · `/fly` · `/god` · `/speed` · `/gm` | Admin: curar, saciar, reparar, volar, ser invulnerable, velocidad y modo de juego |
| `/vanish` · `/invsee` · `/enderchest` · `/whois` · `/near` · `/top` | Admin: hacerse invisible, ver inventarios, ficha y cercanía de jugadores |
| `/tps` · `/broadcast` · `/sudo` · `/nick` · `/clearinv` | Admin: rendimiento, anuncios, actuar como otro jugador, apodos y vaciar inventarios |

Los comandos de administración se pueden abrir a todos los jugadores, uno por uno, con su precio y su espera, en **Administración → Comandos**.

### Instalación

| Dónde | ¿Necesario? |
|---|---|
| Servidor | **Obligatorio** |
| Cliente | **Obligatorio** (el mod añade objetos y pantallas) |

Requiere **Minecraft 1.21.1** y uno de estos cargadores, el mismo en el servidor y en los jugadores:

- **NeoForge 21.1.265 o superior.** No necesita otros mods.
- **Fabric Loader 0.19.5 o superior**, con [Fabric API](https://modrinth.com/mod/fabric-api). En Fabric se usa Trinkets en lugar de Curios, y están los dieciocho addons y los paquetes de contenido.

Los terrenos y el mapa vienen incluidos.

- Configuración del servidor: `config/mochos_esenciales-server.toml` (también desde la pestaña Administración).
- Terrenos: `config/mochos_esenciales-claims-server.toml` (los límites también desde Administración → Terrenos).
- Mapa: `config/mochos_esenciales-clientmap-common.toml`.
- Configuración personal: `config/mochos_esenciales-client.toml` (desde la pestaña Configuración).
- Páginas de ayuda: `config/mochos_esenciales/help/*.md`. El orden lo da el prefijo del archivo (`01-…`) y el título, el primer encabezado. Cada carpeta es una categoría y las imágenes subidas van en `help/imagenes/`. La primera vez se crean cuatro páginas de ejemplo.

Idiomas: **español** e **inglés**.

### Addons

Mods opcionales que se instalan aparte, desde esta misma sección, y necesitan Mochos Esenciales (0.43.0 o posterior para los más nuevos): al instalar un addon, el launcher también instala o actualiza Mochos Esenciales si hace falta. El mod funciona igual sin ellos. Van en el servidor y en los clientes.

- **Mochos Tablist:** editor de la lista de jugadores (Tab) en Administración → Tablist, con vista previa en vivo: fondo, borde, imagen, cabecera y pie con variables, cómo se ve cada jugador (con su prefijo y sufijo) y un **nametag** diseñable sobre la cabeza.
- **Mochos Permisos:** permisos y grupos al estilo LuckPerms con un editor en el juego: nodos de cualquier mod, comandos por grupo y prefijos y sufijos con **chips** diseñados en el chat, la lista de jugadores y el nametag.
- **Mochos Acciones Rápidas:** rueda de acciones al mantener **Z** (pestañas, warps, lugares, banco, terrenos, cambiar de skin, comandos propios…), configurable por cada jugador.
- **Mochos Trabajos:** pestaña Trabajos con niveles, pago en Ceitiles, misiones diarias, ventajas, ranking, eventos x2 e historial, y un editor de trabajos para el administrador.
- **Mochos Apariencia:** pestaña Apariencia para subir skins SD y HD desde un archivo o una URL y elegir la que llevas; todos la ven. Con Mochos Cédula, también tus skins de Mochos.
- **Mochos Tareas:** una lista de tareas por grupo de amigos, con categorías, responsables y estados, y tareas fijadas en pantalla, bajo el Tab o junto al inventario.
- **Mochos Tiempo:** límite de tiempo de juego por día, con hora de recarga y excepciones por jugador.
- **Mochos Anuncios:** tablón de anuncios de los jugadores, con destacados, aviso a todos, botón de viaje y un tablón que se coloca en el mundo.
- **Mochos Misiones:** una campaña de 66 misiones hasta el Dragón del End, con árbol de misiones, recompensas, bloqueos de progresión opcionales y editor en el juego.
- **Mochos Recursos:** paquetes de recursos del servidor desde el juego: sube .zip o añade enlaces, ordénalos, hazlos obligatorios y recárgalos en vivo a todos.
- **Mochos Forja:** editor de items para administradores: nombre y lore con formato, encantamientos, pociones, atributos, luz de colores, editor NBT, objetos guardados, modelos de Blockbench como items, armas, prendas u objetos colocables, editor de las recetas de todas las mesas y ranuras de Curios.
- **Mochos NPCs:** comerciantes de jugadores que venden y compran con su propio inventario y aspecto (también de jugador con skin), aldeanos, NPCs con páginas y botones, misiones aleatorias con recompensas, banqueros, comerciantes de experiencia, editor de entidades y plantillas de NPCs.
- **Mochos Ranking:** rankings de jugadores en una pestaña y en tablones y podios en el mundo, con los tres primeros de pie con su skin; del mundo, la economía, los trabajos y las misiones, totales, semanales o mensuales.
- **Mochos Mapa Web:** el mapa del servidor en el navegador al estilo Diorama, con los jugadores y su skin, waypoints públicos, terrenos y chat; los jugadores no instalan nada.
- **Mochos Carteles:** carteles en el mundo con texto Markdown, imágenes y modelos (también de Blockbench), fijos, girando o mirando al jugador, que al hacer clic ejecutan un comando, abren una ventana o un enlace.
- **Mochos Scripts:** scripts al estilo de Skript en español para crear comandos, eventos, tareas, menús y jefes sin escribir Java, con una pestaña para gestionarlos y un editor web con bloques.
- **Mochos Constructor:** una interfaz para WorldEdit sin comandos: selección dibujada en el mundo, herramientas en un panel, formas, pincel, esquemas con vista previa translúcida, materiales y deshacer, con ediciones repartidas por ticks (necesita WorldEdit en el servidor).
- **Mochos Botines:** cofres de botín con un bloque o un modelo de Blockbench, llaves de colores, premios por rareza y animaciones de apertura (ruleta, rueda, cartas…), cofres de un solo uso por jugador y un botín de bienvenida para los nuevos.

### Combina muy bien con

- **[Diorama](https://modrinth.com/mod/diorama-map)** (opcional, cliente): la pestaña **Mapa** abre el mapa de Diorama con las pestañas encima, y el mapa muestra los terrenos, el mapa explorado compartido, los waypoints compartidos (públicos o por grupo) y los jugadores de tus grupos aunque estén lejos. Compatible con Diorama 0.6.0, 0.6.1, 0.7.0, 0.8.0, 0.8.1, 0.9.0, 0.10.0, 0.10.1, 0.10.2, 0.11.0, 0.13.0, 0.14.0, 0.15.0 y 0.15.1 (desde 0.13.0, los waypoints que comparten los demás salen en la carpeta «Waystones» de Diorama). Los waypoints compartidos que ocultas en Diorama siguen ocultos al volver a entrar. Con Diorama 0.9.0 en un servidor dedicado se usa su propio mapa explorado compartido, y el de Esenciales se pausa (se puede volver a activar en Administración → Módulos).
- **Diorama Addons: Web Map** (servidor): tus terrenos y el chat público en un mapa web en vivo.
- **[LuckPerms](https://luckperms.net/)** (opcional, servidor): decide quién administra (`mochos_esenciales.admin`) y los prefijos y sufijos (meta prefix/suffix), que pueden usar los chips de Mochos Permisos.
- **[Ember's Text API](https://www.curseforge.com/minecraft/mc-mods/embers-text-api)** (opcional, servidor y clientes) e **[Inline](https://www.curseforge.com/minecraft/mc-mods/inline)** (opcional, clientes, necesita Cloth Config): efectos animados y gráficos dentro del texto en la ayuda, los anuncios, el chat y las misiones.

### Acerca de

No está afiliado ni respaldado por los autores de Diorama.
