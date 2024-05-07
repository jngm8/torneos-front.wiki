## Revisión HU 1 - Crear cuenta

| Criterio        | Revisión                                                                                                             |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| Independiente| **Sí** - La historia puede ser implementada y entregada de forma independiente ya que el registro al ser el paso inicial no requiere de otra HU para ser realizada.                                               |
| Negociable      | **Sí** - Los detalles exactos de cómo se implementará la pantalla de crear cuenta pueden ser negociados entre el equipo y el cliente sin problema en aspectos como la vista, colores, campos requeridos para el usuario                      |
| Valiosa         | **Sí** - El registrarse agrega valor al permitir que los usuarios puedan acceder y se inscriban en torneos.            |
| Estimable       | **Sí** - El equipo puede estimar el esfuerzo necesario para implementar el crear la cuenta al no ser tan extensa y tener experiencia en elaboración de registros de usuario                                      |
| Pequeña         | **Sí** - La implementación de la funcionalidad debería ser relativamente pequeña en términos de esfuerzo y se puede determinar su extensión          |
| Testeable       | **Sí** - Se pueden definir criterios claros para probar si la funcionalidad funciona correctamente como registro exitoso de sus credenciales en la base de datos.                           |

## Revisión HU2 - Iniciar Sesión 

| Criterio        | Revisión                                                                                                             |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| Independiente   | **No** - La historia puede ser implementada sin depender de otras HU, pero es necesario los datos de la HU de registro para que el inicio de sesión se complete en su totalidad.                                               |
| Negociable      | **Sí** - Los detalles exactos de cómo se implementa la funcionalidad de inicio de sesión pueden ser negociados entre el equipo y el cliente en temas como el color, organización de espacios                     |
| Valiosa         | **Sí** - Agrega valor al permitir que los usuarios accedan a su cuenta y aprovechen todas las oportunidades de la plataforma.            |
| Estimable       | **Sí** - El equipo puede estimar el esfuerzo necesario para implementar la funcionalidad de inicio de sesión pues ya se tiene experiencia en diseño de inicios de sesión                                      |
| Pequeña         | **Sí** - La implementación del inicio de sesión debería manejable en términos de esfuerzo y alcance         |
| Testeable       | **Sí** - Se pueden definir criterios claros para probar si la funcionalidad de inicio de sesión funciona correctamente como validaciones en la base de datos y la existenicia del usuario junto con la contraseña                       |

## Revisión HU3 - Crear torneo 

| Criterio        | Revisión                                                                                                             |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| Independiente   | **No** - La creación de torneo depende del registro e inicio de sesión, puesto que solo con una cuenta registrada y además con rol de administrador se podrá tener acceso a la creación de torneos.                                               |
| Negociable      | **Sí** - Se puede debatir con el equipo que parámetros agregar para la creación completa de un torneo y sus especificaciones                     |
| Valiosa         | **Sí** - Agrega valor al permitir que los organizadores creen torneos personalizados con toda la información necesaria y que los usuarios vean los torneos para inscribirse            |
| Estimable       | **Sí** - El equipo puede estimar el esfuerzo necesario para implementar la funcionalidad de creación de torneos puesto que en el marco de una semana es más que suficiente su implementación                                  |
| Pequeña         | **Sí** - La implementación de la creación de torneos personalizados no debe tomar mucho timepo y esfuerzo al ser un formulario y tener experiencia en diseño de los mismos        |
| Testeable       | **Sí** - Se pueden definir criterios claros de como ver si se publicó el torneo para probar si la funcionalidad de creación de torneos funciona correctamente determinando si está en la pestaña de torneos y su creación en la base de datos                        |

## Revisión HU4 - Ver torneos disponibles

| Criterio        | Revisión                                                                                                             |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| Independiente   | **Sí** - La historia puede ser implementada y entregada de forma independiente. Tener en cuenta que depende de los torneos que hayan sido publicados por el organizador, pero no significa que la implementación de la HU dependa de si hay torneos publicados o no.                                               |
| Negociable      | **Sí** - Los detalles y variaciones de la implementación de la funcionalidad pueden ser negociados entre el equipo y el cliente en terminos de que información mostrar en la carta y como distribuir la información                       |
| Valiosa         | **Sí** - Agrega valor al permitir que los usuarios vean todos los torneos disponibles y elijan la mejor opción para inscribirse. El core de la aplicación radica en los torneos, por lo que esta HU es valiosa           |
| Estimable       | **Sí** - El equipo puede estimar el esfuerzo necesario para implementar la funcionalidad de visualización de torneos en el marco de una semana                                   |
| Pequeña         | **Sí** - La implementación de la visualización de torneos disponibles debería ser manejable en términos de esfuerzo.         |
| Testeable       | **Sí** - Se pueden definir criterios claros para probar si la funcionalidad de visualización de torneos funciona correctamente, como ver su correcto despliegue                          |

## Revisión HU5 - Ver detalle del torneo

| Criterio        | Revisión                                                                                                             |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| Independiente   | **No** - Esta HU no es independiente pues depende la creación del torneo para poder ver el detalle del mismo                                             |
| Negociable      | **Sí** - Es negociable esta HU pues los términos de que información agregar, como desplegarlo y organizarlo es debatible con el equipo                    |
| Valiosa         | **Sí** - La funcionalidad permitirá a los usuarios deportistas acceder a información detallada sobre los torneos disponibles, lo que les permitirá tomar decisiones informadas sobre en qué torneos participar, lo que mejora su experiencia en la plataforma y aumenta su participación en los eventos deportivos          |
| Estimable       | **Sí** - Se puede estimar el esfuerzo necesario para implementar esta funcionalidad al dividir las tareas requeridas, como el diseño de la interfaz de usuario, la obtención y presentación de los datos del torneo, y la integración con la base de datos existente de la plataforma                                  |
| Pequeña         | **Sí** - La HU es esta perfectamente detallada y pueden evaluarse su alcance y duración.        |
| Testeable       | **Sí** - Se pueden definir criterios de aceptación claros para verificar la implementación exitosa de la historia, como la visualización correcta de la información del torneo, la capacidad de los usuarios para analizar las especificaciones del torneo y la satisfacción general del usuario con la experiencia de usuario proporcionada                   |

## Revisión HU6 - Inscribirse a torneos

| Criterio        | Revisión                                                                                                             |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| Independiente   | **No** - La historia no puede ser implementada y entregada de forma independiente. Para que un cliente se pueda inscribir tiene que estar registrado en la plataforma, es decir, depende de la HU de registro e inicio de sesión.                                            |
| Negociable      | **Sí** - Los detalles exactos de cómo se implementa la funcionalidad pueden ser negociados entre el equipo y el cliente en cuanto a las formas de pago y su estructura |
| Valiosa         | **Sí** - Agrega valor al permitir que los usuarios se inscriban a torneos y participen en competiciones deportivas de forma rápida y sencilla      |
| Estimable       | **Sí** - El equipo puede estimar la duración y esfuerzo pues es una HU sencilla y con un alcance pequeño   |
| Pequeña         | **Sí** - La implementación de la funcionalidad de inscripción a torneos es pequeña pues los datos a llenar en su mayoría ya están dados en otras HU como el usuario   |
| Testeable       | **Sí** - Se pueden definir criterios claros para probar si la funcionalidad de inscripción a torneos funciona correctamente |

## Revisión HU7 - Eliminar Torneo por parte de un Administrador

| Criterio        | Revisión                                                                                                             |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| Independiente   | **NO** - La historia no puede ser implementada y entregada de forma independiente. La eliminación de un torneo depende de otras funcionalidades como la creación de un torneo o el despliegue de la lista de torneos.                                      |
| Negociable      | **Sí** - Los detalles exactos de cómo se implementa la funcionalidad pueden ser negociados entre el equipo y el cliente, especialmente en lo relacionado con la interfaz de usuario y eliminación. |
| Valiosa         | **Sí** - Agrega valor al permitir que los administradores mantengan actualizada la lista de torneos y eliminen aquellos que ya no son relevantes, mejorando la gestión del sistema.      |
| Estimable       | **Sí** - El equipo puede estimar la duración y el esfuerzo necesario para implementar la funcionalidad de eliminación de torneos, ya que es una tarea bien definida y de alcance limitado.   |
| Pequeña         | **Sí** - La implementación de la funcionalidad de eliminación de torneos es pequeña en términos de su alcance y complejidad, ya que implica simplemente la eliminación de un registro existente en la base de datos.   |
| Testeable       | **Sí** - Se pueden definir criterios claros para probar si la funcionalidad de eliminación de torneos funciona correctamente, como verificar que el torneo se elimine de la base de datos y que la lista de torneos se actualice correctamente en la interfaz de usuario. |

## Revisión HU8 - Editar torneo por parte de un Administrador

| Criterio    | Revisión                                                                                                                                                           |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Independiente| **No** - La historia de usuario depende de la funcionalidad previa de "Crear torneos" para que existan torneos que se puedan editar. Por lo tanto, no es completamente independiente.                                                     |
| Negociable  | **Sí** - Aunque la historia depende de la existencia previa de torneos creados, los detalles específicos de cómo se implementará la edición de un torneo existente pueden ser negociados entre el equipo y el cliente. |
| Valiosa     | **Sí** - La capacidad de editar torneos existentes sigue siendo valiosa para mantener actualizada la lista de torneos disponibles, incluso si depende de la funcionalidad previa de "Crear torneos".                              |
| Estimable   | **Sí** - El equipo puede estimar el esfuerzo necesario para implementar la edición de un torneo existente, considerando su dependencia de la funcionalidad de "Crear torneos" y los requisitos específicos de edición.             |
| Pequeña     | **Sí** - Aunque la historia de usuario puede ser más compleja debido a su dependencia de la creación de torneos, aún debería ser relativamente pequeña en términos de esfuerzo y complejidad para su implementación.                     |
| Testeable   | **Sí** - Se pueden definir criterios claros para probar si la funcionalidad de editar un torneo funciona correctamente, incluyendo la modificación exitosa de los detalles del torneo y la actualización de la lista de torneos.     |


