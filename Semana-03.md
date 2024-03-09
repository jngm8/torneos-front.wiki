## Revisión HU 1 - Crear cuenta

| Criterio        | Revisión                                                                                                             |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| Independiente   | Sí - La historia puede ser implementada y entregada de forma independiente ya que otros componentes no dependen de su implementación.                                               |
| Negociable      | Sí - Los detalles exactos de cómo se implementará la pantalla de crear cuenta pueden ser negociados entre el equipo y el cliente sin problema.                      |
| Valiosa         | Sí - Agrega valor al permitir que los usuarios accedan a características exclusivas y se inscriban en torneos.            |
| Estimable       | Sí - El equipo puede estimar el esfuerzo necesario para implementar la funcionalidad de crear la cuenta al no ser tan extensa.                                      |
| Pequeña         | Sí - La implementación de la funcionalidad debería ser relativamente pequeña en términos de esfuerzo.         |
| Testeable       | Sí - Se pueden definir criterios claros para probar si la funcionalidad funciona correctamente como registro exitoso de us credenciales en la base de datos.                           |

## Revisión HU2 - Iniciar Sesión 

| Criterio        | Revisión                                                                                                             |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| Independiente   | Sí - La historia puede ser implementada y entregada en cualquier orden sin depender de otra HU.                                               |
| Negociable      | Sí - Los detalles exactos de cómo se implementa la funcionalidad de inicio de sesión pueden ser negociados entre el equipo y el cliente.                      |
| Valiosa         | Sí - Agrega valor al permitir que los usuarios accedan a su cuenta y aprovechen todas las oportunidades de la plataforma.            |
| Estimable       | Sí - El equipo puede estimar el esfuerzo necesario para implementar la funcionalidad de inicio de sesión.                                      |
| Pequeña         | Sí - La implementación del inicio de sesión debería manejable en términos de esfuerzo.         |
| Testeable       | Sí - Se pueden definir criterios claros para probar si la funcionalidad de inicio de sesión funciona correctamente.                        |

## Revisión HU3 - Crear torneo 

| Criterio        | Revisión                                                                                                             |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| Independiente   | Sí - La historia puede ser implementada y entregada de forma independiente en cualquier orden sin depender de otras HU.                                               |
| Negociable      | Sí - Los detalles exactos de cómo se implementa la funcionalidad pueden ser negociados entre el equipo y el cliente.                      |
| Valiosa         | Sí - Agrega valor al permitir que los organizadores creen torneos personalizados con toda la información necesaria.            |
| Estimable       | Sí - El equipo puede estimar el esfuerzo necesario para implementar la funcionalidad de creación de torneos.                                      |
| Pequeña         | No - La implementación de la creación de torneos personalizados puede requerir un esfuerzo significativo dada su complejidad y requerir de varios componentes.         |
| Testeable       | Sí - Se pueden definir criterios claros como ver si se publicó el torneo para probar si la funcionalidad de creación de torneos funciona correctamente.                           |

## Revisión HU4 - Ver torneos disponibles

| Criterio        | Revisión                                                                                                             |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| Independiente   | Sí - La historia puede ser implementada y entregada de forma independiente. Tener en cuenta que depende de los torneos que hayan sido publicados por el organizador, pero no significa que la implementación de la HU dependa de si hay torneos publicados o no.                                               |
| Negociable      | Sí - Los detalles y variaciones de la implementación de la funcionalidad pueden ser negociados entre el equipo y el cliente.                      |
| Valiosa         | Sí - Agrega valor al permitir que los usuarios vean todos los torneos disponibles y elijan la mejor opción para inscribirse.            |
| Estimable       | Sí - El equipo puede estimar el esfuerzo necesario para implementar la funcionalidad de visualización de torneos pues el esfuerzo en implementar es calculable.                                      |
| Pequeña         | Sí - La implementación de la visualización de torneos disponibles debería ser manejable en términos de esfuerzo.         |
| Testeable       | Sí - Se pueden definir criterios claros para probar si la funcionalidad de visualización de torneos funciona correctamente.                           |

## Revisión HU5 - Filtrar torneos

| Criterio        | Revisión                                                                                                             |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| Independiente   | Sí - La historia puede ser implementada y entregada de forma independiente, pues si bien está relacionada con la visualización de torneos, la HU de filtrar se puede realizar asumiendo que ya puede haber un componente que renderiza los torneos.                                               |
| Negociable      | Sí - Los detalles exactos de cómo se implementa la funcionalidad pueden ser negociados entre el equipo y el cliente.                      |
| Valiosa         | Sí - Agrega valor al permitir que los usuarios filtren los torneos según sus preferencias deportivas y competitivas.            |
| Estimable       | Sí - El equipo puede estimar el esfuerzo necesario para implementar la funcionalidad de filtrado de torneos.                                      |
| Pequeña         | No - La implementación del filtrado de torneos puede requerir un esfuerzo significativo dada su complejidad y variedad de preferencias.         |
| Testeable       | Sí - Se pueden definir criterios claros para probar si la funcionalidad de filtrado de torneos funciona correctamente.                           |

## Revisión HU6 - Inscribirse a torneos

| Criterio        | Revisión                                                                                                             |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| Independiente   | Sí - La historia puede ser implementada y entregada de forma independiente. Para que un cliente se pueda inscribir tiene que estar registrado en la plataforma, es decir, depende de la HU de registro e inicio de sesión. Sin embargo, su implementación es independiente y puede hacerse para después conectar la lógica de negocio.                                           |
| Negociable      | Sí - Los detalles exactos de cómo se implementa la funcionalidad pueden ser negociados entre el equipo y el cliente en cunato a las formas de pago y su estructura |
| Valiosa         | Sí - Agrega valor al permitir que los usuarios se inscriban a torneos y participen en competiciones deportivas mediante la automatización de pago sin intermediación de humanos      |
| Estimable       | No - El equipo puede no llegar a estimar el esfuerzo necesario para implementar la funcionalidad de inscripción a torneos debido al uso de API y la falta de conocimiento sobre el mismo   |
| Pequeña         | No - La implementación de la funcionalidad de inscripción a torneos puede llegar a complicarse al tener que usar API externas a la hora del pago y en consecuencia en términos de esfuerzo.   |
| Testeable       | Sí - Se pueden definir criterios claros para probar si la funcionalidad de inscripción a torneos funciona correctamente |

## Revisión HU7 - Crear fixture

| Criterio        | Revisión                                                                                                             |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| Independiente   | Sí - La historia puede ser implementada y entregada de forma independiente. Como tal la implementación no depende de ninguna HU. Si depende de información que otras HU proporcionan, pero su implementación es independiente                                      |
| Negociable      | Sí - Los detalles pueden ser negociados entre el equipo y el cliente. |
| Valiosa         | Sí - Agrega valor al permitir que los organizadores diseñen un fixture personalizado para sus torneos y no se restrinjan a cierto tipo de torneo                |
| Estimable       | Sí - El equipo puede estimar el esfuerzo necesario para implementar la funcionalidad de diseño de fixture.           |
| Pequeña         | No - La implementación del diseño de fixture puede requerir un esfuerzo significativo debido a su complejidad en terminos de información requerida como equipos, grupos y demás      |
| Testeable       | Sí - Se pueden definir criterios claros para probar si la funcionalidad de diseño de fixture funciona correctamente. |

## Revisión HU8 - Ver resultados

| Criterio        | Revisión                                                                                                             |
|-----------------|----------------------------------------------------------------------------------------------------------------------|
| Independiente   | Sí - La historia puede ser implementada y entregada de forma independiente. La HU en si no depende de otra pues, aunque si necesite consumir información de un backend, la renderización es independiente a la realización del mismo                                           |
| Negociable      | Sí - Los detalles exactos de cómo se implementa la funcionalidad pueden ser negociados entre el equipo y el cliente. |
| Valiosa         | Sí - Agrega valor al permitir que los usuarios accedan a los resultados de sus equipos y rivales para seguir el torneo.|
| Estimable       | Sí - El equipo puede estimar el esfuerzo necesario para implementar la funcionalidad de acceso a resultados.          |
| Pequeña         | No - La implementación del acceso a resultados puede requerir un esfuerzo considerable, especialmente si implica integración con sistemas externos como el backend y su consumo. |
| Testeable       | Sí - Se pueden definir criterios claros para probar si la funcionalidad de acceso a resultados funciona correctamente. |







