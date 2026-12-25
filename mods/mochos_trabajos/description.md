**Mochos Trabajos** es un addon de [Mochos Esenciales](https://mochos.xyz) con el clásico sistema de trabajos de los servidores, pero con una interfaz de verdad: una pestaña **Trabajos** donde ves cuánto ganas, qué te paga cada cosa, tus misiones y tu progreso.

Únete a un trabajo, juega como siempre y cobra en **Ceitiles** directo a tu banco mientras subes de nivel.

### Trabajos

Minero, Leñador, Agricultor, Cazador, Pescador, Constructor, Herrero y Encantador vienen listos para usar; Explorador (paga por cada chunk nuevo que pisas, más en biomas raros) viene desactivado. El administrador puede activarlos, cambiarlos o crear los suyos, también con bloques, objetos, criaturas y biomas de **otros mods** (escribe `aether` en el buscador del editor para ver los de The Aether).

### La pestaña Trabajos

- **Resumen:** nivel, XP, lo ganado hoy frente al límite diario, bonus de nivel y multiplicadores activos.
- **Qué paga:** cuánto te da cada acción a tu nivel, con tus ventajas y el evento activo.
- **Misiones diarias** con recompensas extra que van a tu banco (cuentan aunque hayas llegado al límite diario). Sigue hasta 5 en pantalla con su progreso en tiempo real.
- **Ventajas por nivel:** prisa minera, más pago, más experiencia, botín doble…
- **Ranking** de jugadores e **historial** de los últimos 14 días con gráfico.
- Ganancias junto a la mira mientras trabajas y sonido al subir de nivel (se pueden cambiar en Configuración).

Con el texto enriquecido de Mochos Esenciales, el nombre y la descripción de cada trabajo aceptan **efectos animados** (`<rainbow>Minero</rainbow>`) y objetos dentro del texto.

### Juego limpio

No se paga por romper bloques colocados por jugadores, por criaturas de generadores o huevos, ni en creativo. Repetir lo mismo en el mismo chunk paga cada vez menos. Hay un número máximo de trabajos y una espera para cambiar.

### Para el administrador

- **Administración → Trabajos:** editor de cada trabajo (nombre, icono, color, acciones con su XP y pago, misiones y ventajas).
- **Eventos** de pago o XP x2 para todos durante un tiempo; al empezar y terminar se avisa a todos.
- Los trabajos se guardan en `config/mochos_trabajos/jobs.json` (también se pueden editar a mano y recargar), y se guardan, cargan y comparten como JSON desde **Administración → Configuraciones** de Mochos Esenciales.
- **Paquetes de contenido** (Mochos Esenciales 0.37.0): comparte tus trabajos con «Crear paquete» o instala los de otros desde Administración → Paquetes de contenido. Los mods que usan pasan a ser requisitos del paquete y, si a un servidor le falta alguno, el resumen lo avisa. Al desinstalar un paquete, los jugadores conservan su experiencia. Prueba el paquete de ejemplo **Trabajos del Aether**.
- Con **Mochos Misiones**, las misiones pueden pedir nivel en un trabajo y dar XP de trabajo.
- Con **Mochos Scripts**, tus scripts leen niveles y experiencia, dan experiencia de un trabajo y reaccionan cuando alguien sube de nivel.
- Con **Mochos Ranking**, rankings de cada trabajo («Top mineros», «Top leñadores»…).
- Comandos: `/trabajos` (o `/jobs`) `unirse` · `dejar`, y para admins `admin xp|nivel|unir|misiones|dia|evento|recargar`.

### Instalación

| Dónde | ¿Necesario? |
|---|---|
| Servidor | **Obligatorio** |
| Cliente | **Obligatorio** |

Requiere **Mochos Esenciales 0.39.0 o posterior**: al instalar el addon desde el launcher también se instala, si no lo tienes. Minecraft **1.21.1** y **NeoForge 21.1.265 o superior**, o **Fabric Loader 0.19.5 o superior** (con Mochos Esenciales 0.44.1.4 o posterior para Fabric).

### Otros addons de Mochos Esenciales

- **Mochos Tablist:** diseña la lista de jugadores del servidor.
- **Mochos Acciones Rápidas:** rueda de acciones con una tecla.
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
- **Mochos Botines:** cofres de botín con llaves, premios y animaciones de apertura.
