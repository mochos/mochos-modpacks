**Mochos Forja** es un addon de [Mochos Esenciales](https://mochos.xyz) para crear los items, las armas, las prendas, los objetos y las recetas de tu servidor sin comandos. Añade la pestaña **Forja** para administradores: pon un objeto en la ranura y una **barra lateral** agrupa todas las opciones para personalizarlo (Básico, Aspecto, Efectos y Avanzado), con una vista previa de cómo lo verán los jugadores. Sin objeto, la Forja explica cómo empezar. Arriba tiene las pestañas **Objeto**, **Modelos**, **Criaturas**, **Recetas**, **Curios** (si está instalado) y **Guardados**, y un interruptor de **modo avanzado** para ver los datos NBT y los ids.

### Qué se puede personalizar

- **Nombre y lore** con colores y formato (`&a`, `&#FF8800`, `&l`… y Markdown), con vista previa. Con el texto enriquecido de Mochos Esenciales, también efectos animados como `<rainbow>` o `<wave>`. Las líneas se reordenan, editan y quitan.
- **Encantamientos:** cualquiera, en cualquier item, hasta nivel 255. También libros encantados.
- **Pociones:** poción base, color del líquido y efectos con nivel, duración y partículas. Convierte cualquier item en poción, poción arrojadiza, persistente o flecha con efecto.
- **Atributos:** daño, armadura, velocidad, vida, alcance…, con su operación y la ranura en la que funcionan.
- **Aspecto:** tinte de armaduras de cuero, adornos de armadura (patrón y material), cabezas de jugador y modelos o imágenes propias.
- **Luz:** cualquier item puede iluminar de verdad su alrededor mientras se lleva en la mano, está en el suelo (también bajo el agua) o, si es un objeto colocable, puesto en el mundo, con un brillo y partículas del color que elijas.
- **Barra propia:** una barra de energía, cargas o usos donde va la de durabilidad, del color que quieras. La ponen los scripts o los datos del item.
- **End gateway:** las caras de una textura llamada `end_gateway` se ven como el portal del End, en la mano, en el inventario y puestas en el mundo.
- **Libros:** título, autor, generación y páginas con formato.
- **Comida:** cualquier item puede volverse comestible.
- **General:** cantidad, tipo de item, rareza, brillo de encantamiento, irrompible, resistente al fuego, tamaño de pila, durabilidad, custom model data y ocultar la descripción.
- **Avanzado** (con el modo avanzado): copia el item en SNBT o como comando `/give`, pega un item del portapapeles y edita su `custom_data`.
- **Editor NBT completo:** todos los componentes del item, los cambiados y los de su tipo: edítalos en SNBT, quítalos o vuelve al del tipo de item; añade cualquier componente por su id o edita el item completo en SNBT. Los errores dicen qué falla.

### Plantillas

12 **plantillas en blanco** de distintos materiales (madera, piedra, hierro, oro, diamante, esmeralda, netherita, cobre, amatista, cuero, pergamino y cristal) para crear items nuevos, y 9 **plantillas de luz** (blanca, roja, naranja, amarilla, verde, cian, azul, morada y rosa) que ya brillan. Se sacan con un clic desde la Forja o desde el modo creativo.

### Modelos de Blockbench: items, armas, prendas y objetos

Importa un proyecto de **Blockbench** (`.bbmodel`) o una **imagen PNG**: el juego lo dibuja directamente, **sin paquetes de recursos**, con cubos, mallas, grupos, **texturas animadas** (con la velocidad que elijas) y **texturas luminosas** (modo «Emissive» de Blockbench), que se ven encendidas de noche y brillan con shaders; con shaders, lo que queda detrás de una textura semitransparente se ve bien desde cualquier ángulo. Cada jugador lo descarga del servidor la primera vez y los cambios llegan a todos al momento. La pestaña **Modelos** explica cada tipo al subirlo y lista los modelos con filtros y buscador; desde un objeto, su página **Modelo** cambia el suyo con un clic. Cada modelo puede ser:

- **Item:** cualquier item con tu modelo, en la mano, en el inventario, en el suelo y en marcos.
- **Arma o herramienta:** elige el **tipo** (espada, hacha, pico, pala o azada) y el **material** (de madera a netherita). Se sostiene en diagonal como las del juego y el item pasa a ser esa herramienta (daño, velocidad, durabilidad y lo que mina) sin perder sus cambios. Ideal para armas hechas con un PNG plano.
- **Prenda:** sombreros, camisetas, pantalones o botas para la cabeza, el torso, las piernas o los pies. En la **ranura de armadura** (se dibuja en lugar de la armadura y protege lo que le pongas en Atributos) o **cosmética**, encima de la armadura, en el **Vestuario** (pestaña para todos los jugadores o `/vestuario`) o en las ranuras de **Curios**. Los grupos `cabeza`, `cuerpo`, `brazo_derecho`… (o `head`, `body`, `right_arm`…) siguen esa parte del cuerpo al andar: una camiseta mueve las mangas con los brazos.
- **Objeto colocable:** decoración, peluches o estatuas que se colocan mirando al jugador y al romperlos devuelven el mismo item. Colisión a elegir: ninguna, la forma del modelo o bloque completo, y **sonido** a elegir (madera, cristal, piedra, metal, lana, farol…). Respeta los terrenos y protecciones. Las texturas semitransparentes por las dos caras se ven como **cristal**: el líquido de un vaso se ve a través. Puede tener **asientos** (sillas, bancos o sofás de varias plazas): clic derecho para sentarse en el libre más cercano y Mayús para levantarse; cada uno con su posición y orientación libre o fija (el cuerpo mira hacia un ángulo del objeto y la cámara gira solo los grados que elijas), con vista previa. Los objetos más grandes que un bloque se apuntan, se usan y se rompen desde cualquiera de sus partes.

Los objetos y las herramientas **se agarran por el extremo o por el centro**: una lanza o una espada de doble hoja se empuña por la mitad.

Cada modelo puede tener además un **icono de inventario**: una imagen PNG plana, como las armaduras, que se ve en los inventarios mientras el modelo se sigue viendo en la mano, el cuerpo y el mundo. El icono es parte del modelo: se cambia o se quita desde su engranaje y se borra con él.

### Criaturas

La pestaña **Criaturas** crea animales y monstruos nuevos. Cada uno copia el comportamiento de un mob de Minecraft que eliges en una ventana con buscador entre los **79 mobs con vida** del juego (animales, peces, aldeanos, gólems, illagers, monstruos del Nether y del End…; sin el dragón, el Wither ni el gigante) y le cambias lo demás:

- **Cuerpo:** su **modelo de Blockbench** con sus animaciones (se sube desde el PC), variantes al azar, tamaño, nombre visible, brillo y su **huevo de generación** con sus colores.
- **Comportamiento:** pacífico, neutral u hostil; **qué hace al ser atacado** (nada, huir o contraatacar); velocidad, daño por caída, **bajar planeando** como una gallina, inmune al fuego, arder al sol.
- **Estadísticas:** vida, daño, armadura, empuje y distancia a la que sigue al jugador.
- **Botín:** objetos de Minecraft, de otros mods o **de la Forja**, con cantidad y probabilidad; experiencia; y **objetos que produce** cada cierto tiempo, como los huevos de la gallina.
- **Aparición natural:** biomas o grupos de biomas, frecuencia, tamaño del grupo, de día o de noche y un límite; también aparecen al generarse el terreno nuevo.
- **Cría, doma y montura:** con qué objeto se cría o se doma, si sigue a quien lo lleva y si se monta, con **sus propios asientos** (hasta 16, o ninguno para que nadie la monte) editados sobre una vista previa como las sillas; los grupos «mount» o «asiento» del modelo se proponen como asientos. Las crías de una criatura con modelo propio nacen pequeñas y **crecen** hasta ser adultas.
- **Sonidos:** normal, al ser golpeado, al morir y pasos: los del mob base, cualquiera del juego o **subidos desde el PC** (OGG, MP3, WAV).

Desde el editor se toma su huevo o se invoca delante de ti, y viajan en los **paquetes de contenido** de Mochos Esenciales. Comando `/forja criatura lista|huevo|invocar`.

### Discos de música y cuadros

- **Discos:** sube una canción en OGG, MP3, WAV, MIDI, AIFF o AU (hasta 15 minutos) y conviértela en un disco. Suena en cualquier tocadiscos como un disco vanilla, en 3D (se oye del lado del tocadiscos y baja al alejarse) hasta 64 bloques y quien llega más tarde la oye desde donde va. Su aspecto es el de un disco vanilla a elegir o una imagen PNG propia.
- **Cuadros:** sube una imagen PNG, JPG, GIF animado o PNG animado y elige su tamaño en bloques. Puede **salir al colgar cuadros normales**, con la probabilidad que elijas, o colgarse solo con su propio ítem. Puede ir **sin marco** (solo la imagen pegada a la pared, con sus transparencias).
- **Cuadros de jugadores:** si el admin lo activa, los jugadores crean sus propios cuadros en la pestaña **Mis cuadros** subiendo una imagen de su PC, con nombre, tamaño y sin marco. El admin pone los límites, un **precio** en ceitiles y, si quiere, **aprobación** previa (rechazar devuelve el precio). Nunca salen al colgar cuadros vanilla.

Cada jugador descarga las canciones y las imágenes del servidor, sin paquetes de recursos.

### Paquetes de contenido

Con Mochos Esenciales 0.29.0, los modelos, los objetos guardados, las recetas, los discos y los cuadros viajan en un solo `.zip` y se instalan de una vez desde **Administración → Paquetes de contenido**. Los objetos y los resultados de las recetas muestran su modelo desde la mesa de crafteo, sin tenerlos en la mano, y cada modelo conserva su uso. Al crear un paquete, elegir un objeto añade su modelo y las recetas que lo fabrican.

### Recetas de todas las mesas

En la pestaña **Recetas** están todas las recetas del juego, de datapacks y de otros mods, con filtros por mesa (crafteo, horno, alto horno, ahumador, fogata, cortapiedras, herrería y otras) y por estado, y un buscador que filtra mientras escribes. Cada receta dice si es del juego, creada o cambiada en la Forja. Los **objetos guardados** usados como ingrediente se ven con su modelo y su nombre y valen aunque un script les haya cambiado datos.

- **Desactiva** cualquier receta con un interruptor: nadie podrá fabricarla y desaparece del libro de recetas al momento.
- **Crea recetas** o **cambia las del juego** con casillas como las de cada mesa: pon un item del inventario (los de la Forja se piden con su nombre y modelo) o elígelo de la lista. Cantidad del resultado, experiencia y tiempo de cocción. Las recetas del juego cambiadas se pueden restaurar.
- **Exporta e importa** en el JSON de los datapacks: archivo y portapapeles. Se acepta el archivo exportado, una receta de datapack o una lista de ellas.

Todo se guarda en `config/mochos_forja/recetas.json`, se mantiene tras `/reload` y se aplica a todos los jugadores al instante.

### Ranuras de Curios

Con **Curios** instalado, la pestaña **Curios** crea y quita **tipos de ranura** (anillo, collar, cinturón… o con un id propio) para todos: cuántas tiene cada jugador, qué items aceptan (con su etiqueta o marcados, solo los marcados en la Forja o cualquiera), su dibujo y si es cosmética. El item de la Forja se puede **marcar** para ir en esas ranuras, y a los jugadores conectados se les dan **ranuras extra** (se suman a las de todos y se guardan con el jugador). Los cambios se aplican con «Aplicar», que recarga los datos del servidor.

### Objetos guardados

En la pestaña **Guardados** quedan los items que crees, para sacarlos o dárselos a un jugador cuando quieras, con buscador y filtros por tipo (armas y herramientas, prendas, comida y pociones, colocables…). Los guardados y los modelos se agrupan en **desplegables por categoría** (por ejemplo, el paquete de contenido del que vienen) **o por tipo**. Con el lápiz vuelven a la Forja para **editarlos** y «Guardar los cambios» los actualiza. Cada copia lleva una **marca invisible** con su nombre: **Mochos Scripts** la usa para dar, quitar y reconocer los objetos guardados aunque se gasten, se renombren o se encanten. También con comandos:

- `/forja`: abre la Forja.
- `/forja dar <jugador> <item> [cantidad]`
- `/forja guardar <nombre>`: guarda el item de tu mano (los nombres con espacios van entre comillas).
- `/forja borrar <item>` y `/forja lista`.

Los objetos guardados se guardan, cargan y comparten como JSON desde **Administración → Configuraciones** de Mochos Esenciales.

### Instalación

| Dónde | ¿Necesario? |
|---|---|
| Servidor | **Obligatorio** |
| Cliente | **Obligatorio** |

Requiere **Mochos Esenciales 0.46.0 o posterior**: al instalar el addon desde el launcher también se instala, si no lo tienes. Minecraft **1.21.1** y **NeoForge 21.1.265 o superior**, o **Fabric Loader 0.19.5 o superior** (con Mochos Esenciales 0.44.2.2 o posterior para Fabric). Opcional: **Curios** (en Fabric, **Trinkets**) para llevar las prendas cosméticas en sus ranuras y crear ranuras propias.

Solo los administradores (op con el modo admin) pueden usar la Forja; el Vestuario y Mis cuadros son para todos los jugadores. Los cuadros de jugadores se guardan en `config/mochos_forja/cuadros-jugadores.json`, las criaturas en `config/mochos_forja/criaturas.json` y las categorías de los guardados en `config/mochos_forja/categorias.json`.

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
- **Mochos NPCs:** comerciantes, banqueros y editor de entidades.
- **Mochos Ranking:** rankings de jugadores, con tablones y podios en el mundo.
- **Mochos Mapa Web:** el mapa del servidor en el navegador.
- **Mochos Carteles:** carteles con texto, imágenes y modelos en el mundo.
- **Mochos Scripts:** scripts en español para comandos, eventos y menús, con editor de bloques.
- **Mochos Constructor:** WorldEdit sin comandos, con vista previa de esquemas.
- **Mochos Permisos:** permisos, grupos y prefijos con chips.
- **Mochos Botines:** cofres de botín con llaves, premios y animaciones de apertura.
