## Historias de Usuario

| ID | Nombre | Resumen | Detalla | Revisa |
|----|---------|---------|---------|--------|
| 1 | Crear Cuenta | El usuario deportista puede crear una cuenta en la plataforma y así poder registrarse a los torneos que se publican | Jairo Gomez | Compañero 1 |
| 2 | Iniciar Sesión | El usuario deportista puede iniciar sesión con sus credenciales y acceder a su cuenta con todas las oportunidades que se ofrecen en la plataforma| Jairo Gómez | Compañero 1 |
| 3 | Crear torneo | El administrador crea un torneo y lo publica | Jairo Gómez | Compañero 2 |
| 4 | Ver torneos disponibles | El usuario deportista puede ver todos los torneos disponibles con sus especificaciones | Jairo Gómez | Compañero 2 |
| 5 | Filtrar torneos | El usuario deportista tiene la opción de filtrar a que tipo de torneos se quiere inscribir | Jairo Gómez | Compañero 3 |
| 6 | Inscribirse a torneo | El usuario deportista se inscribe al torneo llenando los datos requeridos | Jairo Gómez | Compañero 3 |
| 7 | Crear Fixture | El administrador organiza las fechas y enfrentamientos del torneo | Jairo Gómez | Compañero 4 |
| 8 | Ver resultados | El usuario deportista tiene acceso a los resultados del torneo donde esta inscrito| Jairo Gómez | Compañero 4 |

## Detalle de Historias De Usuario

### HU 1

| Elemento | Descripción |
|----------|-------------|
| Crear Cuenta | Como usuario deportista, quiero crear una cuenta para tener un perfil exclusivo y poder inscribirme a torneos |
| Criterios de Aceptación| - Dado un usuario que quiere registrarse en nuestro sistema, cuando ingresa su nombre de usuario y contraseña, entonces el sistema puede guardar los datos exitosamente del usuario en la base de datos<br>- **Específico:** Permitir a los usuarios deportistas crear cuentas para acceder a perfiles exclusivos.<br>- **Medible:** Los usuarios deben poder completar el proceso de creación de cuenta sin dificultades.<br>- **Alcanzable:** El proceso de creación de cuenta debe ser intuitivo y accesible desde la plataforma.<br>- **Relevante:** La creación de cuenta es fundamental para acceder a funciones adicionales de la plataforma, como inscribirse en torneos.<br>- **Temporal:** La cuenta debe crearse en un tiempo razonable, por ejemplo, dentro de unos minutos. |

### HU 2

| Elemento | Descripción |
|----------|-------------|
| Iniciar Sesión | Como usuario deportista, quiero iniciar sesión en la plataforma para tener acceso y estar pendiente a nuevos torneos |
| Criterios de Aceptación | - Dado un usuario que quiere ingresar en nuestro sistema, cuando ingresa su nombre de usuario y contraseña y estos son correctos, entonces el usuario puede ingresar exitosamente al home.<br>- **Específico:** Permitir a los usuarios deportistas iniciar sesión en la plataforma <br>- **Medible:** Los usuarios deben poder iniciar sesión con éxito utilizando sus credenciales.<br>- **Alcanzable:** La función de inicio de sesión debe estar correctamente implementada y funcional.<br>- **Relevante:** Iniciar sesión es esencial para acceder a información personalizada y estar al tanto de nuevos torneos.<br>- **Temporal:** El proceso de inicio de sesión debe completarse en segundos.|

### HU 3

| Elemento | Descripción |
|----------|-------------|
| Crear torneo | Como organizador, quiero crear torneos personalizados para ofrecer a mis clientes toda la información sobre el mismo |
| Criterios de Aceptación| Dado un administrador de torneos que quiere personalizar y publicar un torneo cuando ingresa los datos y las fechas del mismo entonces este se verá reflejado en las búsquedas de los deportistas<br>- **Específico:** Permitir a los organizadores crear torneos con información detallada <br>- **Medible:** Los organizadores deben poder agregar detalles como fechas, ubicaciones, reglas, etc.<br>- **Alcanzable:** La plataforma debe proporcionar una interfaz clara y fácil de usar para crear torneos.<br>- **Relevante:** Los organizadores necesitan esta función para ofrecer una experiencia completa a los participantes.<br>- **Temporal:** Los torneos deben crearse sin retrasos significativos.|

### HU 4

| Elemento | Descripción |
|----------|-------------|
| Ver torneos disponibles | Como usuario deportista, quiero ver los todos torneos disponibles para ver cuál es la mejor opción para inscribirme |
| Criterios de Aceptación| - Dado un usuario deportista que tiene interés en inscribirse a torneos cuando ingresa a la página de torneos disponibles entonces podrá ver la mejor opción e inscribirse a este <br>- **Específico:** Mostrar una lista completa de todos los torneos disponibles.<br>- **Medible:** Los usuarios deben poder acceder y explorar todos los torneos fácilmente.<br>- **Alcanzable:** La plataforma debe cargar y mostrar la información de los torneos sin problemas.<br>- **Relevante:** Los usuarios necesitan esta función para tomar decisiones informadas sobre en qué torneos participar.<br>- **Temporal:** La lista de torneos debe actualizarse en tiempo real. |

### HU 5

| Elemento | Descripción |
|----------|-------------|
| Filtrar torneos | Como usuario deportista, quiero filtrar la búsqueda de los torneos para acceder fácilmente a mis preferencias deportivas y competitivas |
| Criterios de Aceptación| - Dado que el usuario deportista quiere especificar sus búsquedas cuando filtra por sus criterios más importantes entonces apreceran los torneos que cumplen los filtros puestos por el usuario <br>- **Específico:** Proporcionar opciones de filtrado para que los usuarios puedan personalizar su búsqueda de torneos.<br>- **Medible:** Los usuarios deben poder aplicar filtros según sus preferencias específicas. <br>- **Alcanzable:** La plataforma debe admitir la funcionalidad de filtrado y mostrar resultados relevantes. <br>- **Relevante: ** El filtrado ayuda a los usuarios a encontrar torneos que se ajusten a sus intereses y habilidades. <br>- **Temporal:** Los resultados filtrados deben mostrarse instantáneamente.|

### HU 6

| Elemento | Descripción |
|----------|-------------|
| Inscribirse a torneo | Como usuario deportista, quiero inscribirme a torneos para participar y competir con otros deportistas |
| Criterios de Aceptación|- Dado un usuario deportista que desea inscribirse a un torneo cuando llene los datos correspondientes a este entonces sera incluido como participante del torneo y tendrá acceso a toda la información del torneo  <br>- **Específico:** Permitir a los usuarios inscribirse en los torneos de su elección.<br>- **Medible:** Los usuarios deben poder completar el proceso de inscripción sin problemas.<br>- **Alcanzable:** La plataforma debe proporcionar un flujo claro y sencillo para la inscripción.<br>- **Relevante:** La inscripción es fundamental para que los usuarios participen en los torneos.<br>- **Temporal:** El proceso de inscripción debe ser rápido y eficiente. |

### HU 7

| Elemento | Descripción |
|----------|-------------|
| Crear Fixture | Como organizador, quiero diseñar un fixture personalizado para tener organizado los partidos del torneo |
| Criterios de Aceptación| - Dado un administrador que desea organizar los encuentros del torneo cuando los equipos estén inscritos y pueda seleccionarlos para armar los encuentros entonces podrá publicar los horarios y enfrentamientos a los usuarios deportistas<br>- **Específico:** Permitir a los organizadores crear un calendario detallado de partidos para el torneo.<br>- **Medible:** Los organizadores deben poder establecer fechas, horas y ubicaciones para cada partido.<br>- **Alcanzable:** La plataforma debe proporcionar herramientas que faciliten la creación y gestión del fixture.<br>- **Relevante:** Un fixture bien organizado mejora la experiencia tanto de organizadores como de participantes.<br>- **Temporal:** El fixture debe estar listo antes de que comience el torneo. |

### HU 8

| Elemento | Descripción |
|----------|-------------|
| Ver resultados | Como usuario deportista, quiero acceder a ver los resultados de mi equipo y de los rivales para estar informado y al tanto del torneo donde compito |
| Criterios de Aceptación| - Dado un usuario deportista que quiere ver los resultados del torneo cuando ingreso al detalle del mismo entonces vere el desempeño tanto de mi equipo como de mis rivales <br>- **Específico:** Permitir a los usuarios ver los resultados de los partidos en los que participan sus equipos.<br>- **Medible:** Los usuarios deben poder acceder a los resultados actualizados en tiempo real.<br>- **Alcanzable:** La plataforma debe mostrar los resultados de manera clara y accesible.<br>- **Relevante:** Acceder a los resultados ayuda a los usuarios a seguir el progreso de sus equipos y rivales.<br>- **Temporal:** Los resultados deben estar disponibles tan pronto como finalicen los partidos. |