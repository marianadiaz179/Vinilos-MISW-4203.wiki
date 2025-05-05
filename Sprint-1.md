_Nota: Para este Sprint se habló en la clase con el profesor Camilo debido a que somos dos integrantes y nos comentó que para esta entrega 1 HU estaría bien, se  espera que para la entrega 2 existan 3 HUs._

# Diagramas de Arquitectura

Nota: Hay elementos como Artista y Coleccionista que aún no están implementados por el alcance de esta entrega pero hacen parte del proyecto.

| Componentes | Contexto  | Paquetes | Dominio |
|----------|---------|----------|---------
![Modelo_Componentes_Vinilos drawio](https://github.com/user-attachments/assets/4aa36a4e-3633-402f-8682-0756881d4939)| ![Modelo_Contexto_Vinilos drawio](https://github.com/user-attachments/assets/2d32ac33-cf54-4d20-bfc6-aed7586fa71c)|  ![Modelo_Paquetes_Vinilos drawio](https://github.com/user-attachments/assets/7cb12831-c59f-4504-a3f8-96da0aed2200)| ![Modelo_Clases_Vinilos drawio](https://github.com/user-attachments/assets/73c23c0b-2693-4dc4-9f71-c913a10ac104)| 

# Estrategia de Pruebas

[Estrategia de Pruebas Vinilos.pdf](https://github.com/user-attachments/files/19932494/Estrategia.de.Pruebas.Vinilos.pdf)

# Resultados de Pruebas E2E Espresso

Para este Sprint el alcance era únicamente una HU, a continuación se encuentra la evidencia de los resultados de las pruebas para [HU001](https://github.com/users/PabloArrietaL/projects/3/views/1?pane=issue&itemId=104166272&issue=PabloArrietaL%7CVinilos-MISW-4203%7C1)

<img width="1512" alt="image" src="https://github.com/user-attachments/assets/fb2f82eb-086e-482f-9813-6135d1ade865" />

En esta entrega, se implementó exitosamente la estrategia de pruebas E2E para validar la funcionalidad definida en [HU001](https://github.com/users/PabloArrietaL/projects/3/views/1?pane=issue&itemId=104166272&issue=PabloArrietaL%7CVinilos-MISW-4203%7C1), asegurando que la navegación desde la pantalla principal hasta el la vista de Albums se realice correctamente. Las pruebas verificaron que los elementos clave, como el título, la lista de álbumes, la descripción y el estado del ProgressBar, se muestren adecuadamente al usuario. Esta estrategia permitió asegurar que los requisitos funcionales de la HU se cumplieron de manera efectiva, validando el comportamiento esperado de la aplicación en un flujo completo de interacción.

# Bitácora Semana 3

Durante la segunda semana, el equipo de trabajo, conformado únicamente por Diego y Mariana, se centró en la revisión de la entrega del Sprint 1, para lo cual se revisaron los requerimientos y se ajustaron las tareas conforme a la nueva distribución de trabajo.

En paralelo, se llevó a cabo una retropectiva en la que ambos miembros del equipo discutieron los avances y desafíos enfrentados durante la semana. Se plantearon acciones para mejorar la colaboración y optimizar el uso del tiempo, dado que ahora el equipo está conformado solo por dos personas. Durante la retrospectiva, se acordó ajustar el backlog del proyecto para reflejar esta nueva situación, reduciendo la carga de trabajo en las próximas semanas y reordenando las tareas en función de las prioridades actuales.

Diego asumió la responsabilidad de comenzar con la implementación del patrón MVVM (Model-View-ViewModel), específicamente para abordar la HU001 (Historia de Usuario 1), que está relacionada con la carga y presentación del catálogo de álbumes. En este sentido, Diego comenzó a trabajar en la estructura del proyecto y en la integración del backend para asegurar que los datos del catálogo se obtengan y presenten correctamente, sin afectar la experiencia del usuario.

Por otro lado, Mariana se encargó de trabajar en la estrategia de pruebas para validar las funcionalidades de la aplicación, especialmente la navegación por el catálogo y la consistencia visual de la presentación de los álbumes. Además, Mariana dedicó tiempo a la documentación de la solución propuesta para Vinilos, detallando los pasos que se seguirán para implementar la funcionalidad, así como la elección de las herramientas de pruebas. Mariana también comenzó a trabajar en la planificación de las pruebas automatizadas, identificando los flujos críticos y preparando el entorno para la implementación con Espresso.

El ambiente de trabajo fue dinámico y orientado a la mejora continua. Se logró mantener una comunicación efectiva entre los miembros del equipo, y todos los avances fueron documentados adecuadamente. Al final de la semana, se dejó preparado el terreno para la próxima fase, donde se dará seguimiento tanto a la implementación del MVVM como a las pruebas automatizadas que se realizarán la próxima semana.

La próxima reunión se fijó para el lunes, en la que se actualizarán los avances y se planificarán las siguientes tareas del proyecto.

# Bitácora Semana 4

Durante la cuarta semana, el equipo de trabajo, conformado por Diego y Mariana, continuó con la implementación de los patrones de arquitectura necesarios para el proyecto. En esta ocasión, Mariana retomó el desarrollo del código para finalizar la implementación del patrón Repository, así como para completar los detalles pendientes de la estructura basada en MVVM (Model-View-ViewModel). Esta labor fue crucial para consolidar una base sólida que permita una correcta separación de responsabilidades en la aplicación.

Posteriormente, el equipo se reunió para discutir en detalle la estrategia de abordaje de la HU001 (Historia de Usuario 1) y la construcción del homepage. A partir de esta sesión de trabajo colaborativo, se definieron las prioridades y la distribución de tareas para asegurar que ambos elementos quedaran correctamente implementados. Mariana se concentró en el desarrollo del homepage, asegurándose de integrar adecuadamente el acceso al catálogo de álbumes utilizando el patrón Repository ya finalizado.

Mientras tanto, Diego enfocó sus esfuerzos en la ejecución de pruebas utilizando Espresso, con el objetivo de validar la estabilidad de la navegación y la presentación de los datos en la aplicación. Se priorizaron los flujos críticos previamente identificados en la planificación de pruebas de la semana anterior, garantizando así una cobertura adecuada en la validación de la funcionalidad.

Al culminar la semana, se generó una versión APK de la aplicación, la cual fue instalada y probada en un dispositivo real. Esta prueba permitió verificar la correcta integración de las funcionalidades, la respuesta de la aplicación bajo condiciones reales y la identificación de ajustes menores que serán abordados en la siguiente etapa.

# Cierre de Sprint

## Retrospectiva
https://miro.com/welcomeonboard/UUxIQWE4R2xncUdPajJ6TkxXbVd5eURzYmtaMVBpNEZSK05wK1FEdnVFT2wvSUNWaGFCb0cxOVBBMFdPVFhhU3EweWhSRGM5dnYwckZOeHdhT2VxeFZSUGdnMTBmMTRHUDVPRjQrVjYxQmJ3WHlPb0oxbG1mUUNMdC8wdDZUdlBBd044SHFHaVlWYWk0d3NxeHNmeG9BPT0hdjE=?share_link_id=212214315112

![Retrospectiva - G13](https://github.com/user-attachments/assets/0532a8a4-a488-4bf6-b48a-b49025edf8df)

Este sprint se ha finalizado cumpliendo con todo lo acordado y necesario para la entrega pero hubo múltiples desacuerdos y falta de coordinación en el equipo que llevaron que debido a manejo del tiempo diferente se decidiera separar el equipo, la retrospectiva fue importante para identificar esto

## Estimación

Al finalizar el Sprint 1, se realizó un análisis de estimación con el objetivo de evaluar la precisión de las estimaciones iniciales y detectar oportunidades de mejora para el Sprint 2. A continuación, se presenta una tabla comparativa entre el tiempo estimado y el tiempo real dedicado a cada tarea.

<img width="544" alt="image" src="https://github.com/user-attachments/assets/5eb6a74c-bee4-4a12-899a-d46af8dde899" />


Se ha adicionado un gráfico para visualizar correctamente la diferencia entre el tiempo estimado y el real

<img width="593" alt="image" src="https://github.com/user-attachments/assets/ec870849-0b6d-4a24-bed2-92ce75e067fd" />

En general, se observa una desviación negativa, lo que indica que la mayoría de las tareas requirieron menos tiempo del estimado. La única excepción fue la tarea de construcción de la arquitectura base, la cual tomó más tiempo del previsto. Esta desviación se atribuye principalmente a problemas de coordinación y al proceso de familiarización del equipo con las herramientas utilizadas, por lo que no representa un error significativo en la estimación inicial.

Como conclusión, se sugiere ajustar las estimaciones para el siguiente sprint, asumiendo que las tareas relacionadas con el desarrollo de historias de usuario podrían requerir aproximadamente una hora menos que lo estimado previamente.

## Velocidad

Al analizar la velocidad del equipo durante la Iteración 1, se elaboró un gráfico de Burn Down Chart con base en los datos de trabajo estimado y real por día. En la siguiente tabla se muestra la evolución del trabajo pendiente a lo largo del sprint, donde se comparan el trabajo ideal (que representa una finalización constante y uniforme del trabajo) y el trabajo real (que refleja el progreso efectivo del equipo).

<img width="250" alt="image" src="https://github.com/user-attachments/assets/e1704b31-530f-4a0c-8603-7acf6d64ce88" />

A partir de estos datos se generó el gráfico correspondiente, en el cual se puede observar que la línea de trabajo pendiente (real) se mantuvo por encima de la línea ideal durante la mayor parte del sprint.

<img width="683" alt="image" src="https://github.com/user-attachments/assets/56ed9527-0206-43dd-a4df-58d5fb46ff2f" />

Esto indica que el equipo avanzó más lentamente de lo planeado inicialmente. Sin embargo, a pesar de esta diferencia en el ritmo, todas las tareas fueron completadas dentro del plazo establecido. Este resultado muestra que el equipo fue capaz de adaptarse, recuperar el ritmo y cumplir los objetivos del sprint. Para iteraciones futuras, será importante distribuir mejor el esfuerzo diario y considerar los factores que pueden afectar la velocidad real del equipo.

