# Diagramas de Arquitectura

Nota: Hay elementos como Artista y Coleccionista que aún no están implementados por el alcance de esta entrega pero hacen parte del proyecto.

| Componentes | Contexto  | Paquetes | Dominio |
|----------|---------|----------|---------
![Modelo_Componentes_Vinilos drawio](https://github.com/user-attachments/assets/4aa36a4e-3633-402f-8682-0756881d4939)| ![Modelo_Contexto_Vinilos drawio](https://github.com/user-attachments/assets/2d32ac33-cf54-4d20-bfc6-aed7586fa71c) |![Modelo_Paquetes_Vinilos drawio](https://github.com/user-attachments/assets/4f82eb30-c397-4711-847e-c1efef29ecce)| ![Modelo_Clases_Vinilos drawio](https://github.com/user-attachments/assets/73c23c0b-2693-4dc4-9f71-c913a10ac104)| 

# Estrategia de Pruebas

[Estrategia de Pruebas Vinilos - Sprint 2.pdf](https://github.com/user-attachments/files/20151567/Estrategia.de.Pruebas.Vinilos.-.Sprint.2.pdf)

# Resultados de Pruebas E2E Espresso

Para este Sprint el alcance era agregar otra HU, a continuación se encuentra la evidencia de los resultados de las pruebas para [HU002](https://github.com/users/PabloArrietaL/projects/3/views/1?pane=issue&itemId=104166283&issue=PabloArrietaL%7CVinilos-MISW-4203%7C2)

<img width="1468" alt="image" src="https://github.com/user-attachments/assets/213bd7bc-e6b3-43ce-85ea-c019c516b896" />

# Code Inspection

A continuación se pueden observar los resultados del inspector de código que genera Android Studio

<img width="806" alt="image" src="https://github.com/user-attachments/assets/ea6efb61-c21f-4e45-bca4-0f337648d9a8" />

# Micro Optimizaciones

## Unused resourced

En primer lugar se realizó una micro optimización al eliminar los elementos que no están siendo usados por el código (Se puede verificar en la rama `feature/hu002-espresso-tests`) como se señala en la inspección de código, principalmente en los archivos de circle_shape, strings, dimens y themes. Inicialmente se veía de esta forma el inspector de código:

<img width="668" alt="image" src="https://github.com/user-attachments/assets/1f922a54-50f1-4994-a278-96b62637bbdf" />

Despues de realizar los ajustes y eliminar los archivos no utilizados se puede verificar en el inspector de código que ya no salen los warning relacionados a _'Unused resources'_

<img width="546" alt="image" src="https://github.com/user-attachments/assets/c7cd760c-528f-4c21-ad84-42c3bc53073f" />

## Actualización de permisos de almacenamiento (Scoped Storage)

Como parte de las micro optimizaciones aplicadas al proyecto, se actualizó el uso de permisos obsoletos relacionados con el acceso al almacenamiento externo. El permiso READ_EXTERNAL_STORAGE fue reemplazado por los nuevos permisos granulares introducidos en Android 13: READ_MEDIA_IMAGES, READ_MEDIA_VIDEO y READ_MEDIA_AUDIO, de acuerdo con las mejores prácticas actuales y las políticas de Google Play.

Esto mejora la compatibilidad con versiones recientes de Android y reduce errores relacionados con accesos no permitidos, alineando el proyecto con el modelo de Scoped Storage que ofrece mayor seguridad y control sobre los archivos multimedia.

<img width="1386" alt="image" src="https://github.com/user-attachments/assets/da407699-6ace-4554-a8b4-d9df9e0079b1" />

Esta mejora se aplicó en la rama `feature/micro-optimization-storage-permissions`.

# Buenas Prácticas para el Consumo de Memoria

## Optimización de Renderizado: Overdraw del Layout Principal

Durante el análisis estático del layout principal de la pantalla (archivo XML), Android Lint emitió un warning por overdraw. Este ocurre cuando el sistema dibuja múltiples fondos en capas innecesarias, afectando negativamente el rendimiento de la interfaz.

El overdraw ocurre cuando se dibujan múltiples fondos innecesarios, lo que no solo afecta al rendimiento visual, sino que también incrementa el consumo de memoria gráfica.

<img width="1356" alt="image" src="https://github.com/user-attachments/assets/a83d7772-6655-4b5a-b8a5-6aed3644ddb2" />

Se eliminó el atributo android:background del ScrollView en el layout principal, evitando así el renderizado redundante

<img width="1027" alt="image" src="https://github.com/user-attachments/assets/30210519-cc0a-45d8-9c7c-2de1f054da70" />

Eliminar fondos redundantes es una buena práctica de optimización visual en Android. En este caso, confiamos en el tema para definir el fondo, evitando un overdraw innecesario. El código de esta optimización se puede encontrar en esta rama `feature/micro-optimization-overdraw`

## Implementación de Caché para Optimización de Memoria

Para mejorar el rendimiento de la aplicación y optimizar el uso de memoria, se implementó un sistema de caché para almacenar los comentarios de los álbumes. Este enfoque permite reducir el número de peticiones repetidas y reutilizar datos almacenados, lo cual es especialmente útil cuando los datos no cambian frecuentemente.

CacheManager: El CacheManager es una clase singleton que utiliza un HashMap para almacenar los comentarios de cada álbum, identificados por su albumId.

<img width="771" alt="image" src="https://github.com/user-attachments/assets/6c42ea36-b415-49db-ad4d-91498f8278a3" />

El código de esta optimización se puede encontrar en esta rama `feature/cache-comments`

# Buenas Prácticas para ANRs

## Corrutinas

Para mejorar el desempeño y prevenir ANRs (Application Not Responding), se implementaron corrutinas en la aplicación. Las corrutinas permiten realizar tareas asincrónicas sin bloquear el hilo principal, asegurando que la UI siga siendo receptiva, especialmente durante operaciones de red.

En el archivo `NetworkServiceAdapter.kt`, las corrutinas fueron implementadas para manejar las solicitudes de red de manera asíncrona, evitando bloqueos y garantizando una experiencia de usuario más fluida.

<img width="946" alt="image" src="https://github.com/user-attachments/assets/3f861fb1-6ddf-421f-a708-6d6f23e36ab0" />

## Optimización del RecyclerView con DiffUtil

En el AlbumsAdapter, se estaba utilizando notifyDataSetChanged() cada vez que se asignaba una nueva lista de álbumes. Este enfoque provoca una invalidación total del RecyclerView, obligando al LayoutManager a volver a generar y relayoutar todos los ítems visibles, lo cual impacta negativamente el rendimiento, especialmente en listas grandes.

<img width="707" alt="image" src="https://github.com/user-attachments/assets/f91dd3e4-9523-492f-a884-0de82b7819d0" />

Se implementó DiffUtil, una utilidad de Android que compara dos listas y calcula eficientemente las diferencias entre ellas. De este modo, el RecyclerView actualiza solo los ítems que han cambiado.

<img width="725" alt="image" src="https://github.com/user-attachments/assets/7866ff37-3163-4f4b-8a6c-d26a115f4cb7" />

Y el setter en el Adapter se ha actualizado para ya no utilizar notifyDataSetChanged()

`var albums: List<Album> = emptyList()`
    `set(value) {`
        `val diffResult = DiffUtil.calculateDiff(AlbumDiffCallback(field, value))`
        `field = value`
        `diffResult.dispatchUpdatesTo(this)`
    `}`

Esto se aplicó en los otros elementos que mostraba el inspector de código, es decir, en Comments y Home y se pueden observar en la rama 
`feature/micro-optimization-optimize-recyclerview`

# Profiler

## Resultados Antes

### **Capture System Activities (System Trace)**

<img width="1442" alt="image" src="https://github.com/user-attachments/assets/c44a8861-5430-4699-bc31-35eb054bbfcd" />

### **CPU HotSpots**

<img width="1465" alt="image" src="https://github.com/user-attachments/assets/f132aa86-1920-4989-a8fa-7105094f7814" />

### **Memory Consumption**

<img width="1481" alt="image" src="https://github.com/user-attachments/assets/4191bb9a-87c3-40fa-9d65-8310d8e4a1de" />

### **Live Telemetry**

<img width="1473" alt="image" src="https://github.com/user-attachments/assets/b082d927-611b-4bbd-b6a5-0bc6109871f2" />

## Resultados Despues

### **Capture System Activities (System Trace)**

<img width="1475" alt="image" src="https://github.com/user-attachments/assets/69965f4b-56af-4973-9b21-281c47b67623" />

### **CPU HotSpots**

<img width="1472" alt="image" src="https://github.com/user-attachments/assets/36fdb328-c560-46ae-8449-c6ee03b3bbff" />

### **Memory Consumption**

<img width="1442" alt="image" src="https://github.com/user-attachments/assets/26097396-1d4b-4b3c-82e6-6b10abbcac92" />

### **Live Telemetry**

<img width="1456" alt="image" src="https://github.com/user-attachments/assets/d1414977-a800-48eb-b8df-4caf293fec4d" />

## Análisis de Desempeño

Como se había mencionado en los tutoriales, en muchos casos las micro optimizaciones no generan cambios drásticos en las métricas mostradas por Android Profiler. Sin embargo, tras aplicar algunos ajustes puntuales en el código como se evidencia en la sección de micro optimizaciones se pueden ver algunos cambios sutiles.

* **Uso de CPU:** En la vista de CPU HotSpots se aprecia que, tras las optimizaciones, la CPU no se eleva tanto como en la versión anterior. Esto sugiere una mejor gestión del procesamiento en segundo plano y una reducción de operaciones innecesarias durante la navegación y carga de contenido.

* **Consumo de memoria:** En el gráfico de Memory Consumption se nota una mejora importante: la línea punteada que representa el umbral crítico de memoria ya no es superada en la nueva versión. Esto indica que las fugas de memoria han sido mitigadas o eliminadas, y que las asignaciones de objetos se están manejando de forma más eficiente.

* **Estabilidad del sistema:** En el System Trace y la Live Telemetry, se observa un comportamiento más estable y menos saturación del hilo principal. No se detectaron ANRs ni bloqueos durante la interacción del usuario.

Estos resultados confirman que, aunque las optimizaciones aplicadas son micro en escala, tienen un impacto positivo en la experiencia general del usuario, particularmente en la fluidez y estabilidad de la aplicación bajo uso continuo o intensivo.


# Bitácora Semana 5

Durante la quinta semana, se produjo un cambio en la dinámica del equipo, ya que Mariana continuó trabajando de forma individual en el desarrollo del proyecto. 

En primer lugar, se revisó el feedback recibido tras la finalización del Sprint 1, lo que permitió identificar tanto aciertos como áreas de mejora. A partir de esta retroalimentación, Mariana llevó a cabo un análisis detallado de la velocidad alcanzada durante el sprint anterior, contrastándola con las estimaciones iniciales. Este ejercicio permitió ajustar las proyecciones para los sprints siguientes, con el fin de lograr una planificación más realista y sostenible.

Como parte del proceso de mejora continua, también se realizó la retrospectiva correspondiente al Sprint 1. Esta instancia fue fundamental para reflexionar sobre los desafíos enfrentados, los aprendizajes adquiridos y las acciones concretas que se pueden aplicar en adelante para optimizar el flujo de trabajo.

Una vez completadas estas actividades, se dio inicio al Sprint 2, centrando el esfuerzo en el desarrollo de la Historia de Usuario 002 (HU002). En esta etapa, Mariana comenzó a trabajar con corutinas para optimizar el manejo de operaciones asincrónicas dentro de la aplicación, así como en la implementación de mecanismos de caché que permitan mejorar el rendimiento y la experiencia de usuario. Estos avances sientan las bases para una aplicación más eficiente y robusta en sus próximas entregas.

# Bitácora Semana 6

Durante la sexta semana, se continuó con el desarrollo del proyecto, manteniendo el enfoque en la Historia de Usuario 002 (HU002). Como primer paso, se ajustó la estrategia de pruebas para dar mayor énfasis a los aspectos de desempeño, en respuesta al feedback recibido. Esta decisión permitió alinear mejor los criterios de calidad con las expectativas del usuario final y los objetivos técnicos del producto.

Posteriormente, se llevaron a cabo pruebas de extremo a extremo (E2E) para validar la funcionalidad completa de HU002 en un entorno controlado, asegurando que todos los componentes interactuaran correctamente y sin generar errores. Estas pruebas fueron clave para detectar posibles cuellos de botella o problemas de integración tempranamente.

Con base en los resultados obtenidos, se implementaron micro-optimizaciones en el código, acompañadas de la incorporación de buenas prácticas relacionadas con el consumo de memoria y la prevención de ANRs. Estas mejoras no solo contribuyeron a la estabilidad de la aplicación, sino que también facilitaron un análisis más preciso mediante el uso de herramientas de profiling.

El análisis del rendimiento en el profiler evidenció cambios sutiles pero significativos que mejoran la experiencia de usuario, especialmente en términos de fluidez y tiempos de respuesta. Estos hallazgos servirán como referencia para seguir fortaleciendo el desempeño de la aplicación en las siguientes etapas del desarrollo.