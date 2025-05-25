# Diagramas de Arquitectura

| Componentes | Contexto  | Paquetes | Dominio |
|----------|---------|----------|---------
![Modelo_Componentes_Vinilos drawio](https://github.com/user-attachments/assets/4aa36a4e-3633-402f-8682-0756881d4939)| ![Modelo_Contexto_Vinilos drawio](https://github.com/user-attachments/assets/2d32ac33-cf54-4d20-bfc6-aed7586fa71c) |![Modelo_Paquetes_Vinilos drawio](https://github.com/user-attachments/assets/4f82eb30-c397-4711-847e-c1efef29ecce)| ![Modelo_Clases_Vinilos drawio](https://github.com/user-attachments/assets/73c23c0b-2693-4dc4-9f71-c913a10ac104)| 

# Estrategia de Pruebas

[Estrategia de Pruebas Vinilos - Sprint 3.pdf](https://github.com/user-attachments/files/20275824/Estrategia.de.Pruebas.Vinilos.-.Sprint.3.pdf)

# Resultados de Pruebas

## Espresso Testing

Para este Sprint no se agregaron más HUs debido a que el alcance para una persona es de dos HUs, a continuación se encuentra la evidencia de los resultados de las pruebas para [HU001](https://github.com/users/PabloArrietaL/projects/3/views/1?pane=issue&itemId=104166272&issue=PabloArrietaL%7CVinilos-MISW-4203%7C1) y [HU002](https://github.com/users/PabloArrietaL/projects/3/views/1?pane=issue&itemId=104166283&issue=PabloArrietaL%7CVinilos-MISW-4203%7C2)

<img width="1512" alt="image" src="https://github.com/user-attachments/assets/fb2f82eb-086e-482f-9813-6135d1ade865" />

<img width="1468" alt="image" src="https://github.com/user-attachments/assets/213bd7bc-e6b3-43ce-85ea-c019c516b896" />

## Monkey Testing

Se llevaron a cabo pruebas de reconocimiento utilizando Monkey Testing desde Android Studio, ejecutando simulaciones con 1,000 y 10,000 eventos para evaluar el comportamiento de la aplicación ante interacciones aleatorias.

Los resultados se encuentran registrados en los archivos correspondientes. En las pruebas con 1,000 eventos no se presentaron errores, lo que indica un comportamiento estable bajo carga moderada. Sin embargo, al incrementar a 10,000 eventos se identificaron fallos relacionados con la navegación, específicamente intentos de acceder a destinos no válidos desde ciertos fragmentos.

Estos hallazgos evidencian oportunidades claras de mejora en la gestión de la navegación dentro de la aplicación, especialmente en escenarios de uso intensivo o inesperado.

* [monkey_log_1000.txt](https://github.com/user-attachments/files/20428642/monkey_log_1000.txt)
* [monkey_log_10000.txt](https://github.com/user-attachments/files/20428643/monkey_log_10000.txt)

## Firebase Test Lab

Se realizaron pruebas automatizadas en Firebase Test Lab para validar el funcionamiento de la aplicación en distintos dispositivos y versiones de Android. Estas pruebas permitieron detectar errores de sistema, problemas de conectividad (como el uso de tráfico HTTP no permitido), y fallos de rendimiento.

<img width="1192" alt="image" src="https://github.com/user-attachments/assets/54ef9d19-7c25-4063-83c9-ee61d474f56b" />

<img width="1177" alt="image" src="https://github.com/user-attachments/assets/1c976eff-67bc-4a31-ba0c-81ae41a15d45" />

<img width="1184" alt="image" src="https://github.com/user-attachments/assets/3c39100a-5db6-4669-902c-d000331bb879" />

# Accesibilidad

La accesibilidad es un aspecto fundamental en el desarrollo de aplicaciones móviles, ya que garantiza que todos los usuarios, incluidas personas con discapacidades, puedan interactuar con la aplicación de manera efectiva. A continuación se presentan los resultados de distintas pruebas realizadas para evaluar el cumplimiento de buenas prácticas de accesibilidad en la aplicación.

## Accesibility Scanner

Se utilizó una herramienta de evaluación externa de accesibilidad para analizar distintas pantallas de la aplicación. Esta herramienta identifica problemas relacionados con el contraste, etiquetas ausentes, jerarquía de navegación y elementos no accesibles

| Home Page | Lista Album | Lista Album | Lista Album |
|-----------|-------------|-------------|------------------|
| <img width="276" alt="image" src="https://github.com/user-attachments/assets/603f86e7-fb33-468a-a2ff-ce2f432e68b3" />| <img width="274" alt="image" src="https://github.com/user-attachments/assets/557b2937-157a-4a90-9f90-cc1ae576adbc" /> | <img width="273" alt="image" src="https://github.com/user-attachments/assets/ec97dea2-0d1f-449f-b12c-31e4a9a14e98" /> | <img width="274" alt="image" src="https://github.com/user-attachments/assets/7cb3c408-25c3-400b-a0d1-90be741ffc18" /> | <img width="268" alt="image" src="https://github.com/user-attachments/assets/d30c4ee7-f7cf-4391-a21a-c80391ecf9d7" /> |

| Lista Album | Detalle Album | Detalle Album | Detalle Album |
|-----------|-------------|-------------|------------------|
| <img width="268" alt="image" src="https://github.com/user-attachments/assets/d30c4ee7-f7cf-4391-a21a-c80391ecf9d7" /> | <img width="274" alt="image" src="https://github.com/user-attachments/assets/d8a589e9-0eef-4d00-a3d3-e4df4e0100b6" /> | <img width="275" alt="image" src="https://github.com/user-attachments/assets/cb711bea-b177-4461-b282-e950429e38c0" /> | <img width="282" alt="image" src="https://github.com/user-attachments/assets/32ddd858-9566-4a9b-8a33-b606608dd9a9" /> |

------------

<img width="279" alt="image" src="https://github.com/user-attachments/assets/c134b667-f9bc-4610-8b07-6d3ed5626e93" />

Al realizar este análisis se hicieron las correcciones que eran sugeridas por el Scanner, como ajustar el toolbar y las descripciones de los elementos para mejorar la experiencia de Talkback, asi como el contraste para mejor visibilidad. Las mejoras se han registrado en la siguiente rama: `feature/accesibility-scanner-improvements`

Se hizo el escaneo de nuevo y podemos ver que exitosamente ya no se sugieren cambios

<img width="278" alt="image" src="https://github.com/user-attachments/assets/e3d73248-546f-461d-a68f-7d77cb7296d2" />

## Talkback

Se realizó una prueba manual utilizando Talkback, el lector de pantalla de Android, para verificar la experiencia de usuario para personas con discapacidad visual. La prueba incluyó navegación por voz, lectura de elementos interactivos y validación de etiquetas.

[Demo Aplicación con Talkback](https://uniandes-my.sharepoint.com/:v:/g/personal/m_diaza2_uniandes_edu_co/EbJAgAa8QrNIkv5R7Btc_ZABPSzyl6HhTH8LRecKNc9OnQ?e=BTRbxJ)

## Code Inspector - Accesibilidad

Se utilizó el Code Inspector de Android Studio para identificar advertencias y errores de accesibilidad directamente en el código. Esta herramienta ayuda a detectar problemas estructurales como la falta de contentDescription, bajo contraste de color o estructuras semánticas incorrectas.

<img width="631" alt="image" src="https://github.com/user-attachments/assets/1e47d178-5ced-45ea-98b8-621b70602d13" />

Al realizar este análisis se hicieron las correcciones que eran sugeridas por el inspector, principalmente correcciones en el content description de varias imagenes. Las mejoras se han registrado en la siguiente rama: `feature/code-inspector-improvements`

<img width="564" alt="image" src="https://github.com/user-attachments/assets/04255e7c-8cdb-4906-ae82-945f06a6b5e7" />

Y como se puede visualizar ya no salen sugerencias en la sección de Accesibility

# Code Inspection - Generalidades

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

# Bitácora Semana 7

Durante la séptima semana se llevó a cabo el cierre del Sprint 2, lo cual incluyó una retrospectiva detallada, así como un análisis de la estimación y la velocidad alcanzada en comparación con lo planificado. Esta revisión permitió identificar avances sostenidos en la eficiencia del desarrollo, así como ajustar nuevamente las proyecciones para los siguientes sprints, reforzando el enfoque en la entrega de valor continuo.

Como parte del compromiso con la calidad del producto, se ajustó la estrategia de pruebas para incorporar nuevas dimensiones: las pruebas de reconocimiento y accesibilidad. Esta decisión respondió tanto a lineamientos de buenas prácticas como a la necesidad de ofrecer una aplicación más inclusiva y usable para distintos perfiles de usuario.

Posteriormente, se dio inicio al trabajo específico sobre la accesibilidad de la aplicación. Para ello, se utilizaron herramientas como Accessibility Scanner, TalkBack y el Code Inspector de Android Studio. Estas pruebas permitieron evaluar el cumplimiento de estándares de accesibilidad y detectar barreras que podrían afectar la experiencia de usuarios con necesidades específicas.

A partir de los hallazgos identificados durante esta fase de evaluación, se comenzó a trabajar en una serie de mejoras dirigidas a resolver los problemas detectados. Estas incluyen ajustes en la estructura del layout, etiquetado de componentes, mejoras en el contraste de colores y una navegación más fluida.

# Bitácora Semana 8

Durante la octava semana se atendió la retroalimentación recibida, enfocándose en mejorar los aspectos de accesibilidad previamente evaluados. Se realizaron ajustes adicionales basados en las recomendaciones detectadas, con el fin de seguir avanzando hacia una experiencia de usuario más inclusiva.

En paralelo, se complementó la wiki del proyecto con los elementos de documentación que estaban pendientes, asegurando una trazabilidad clara del desarrollo y del proceso de pruebas. También se incluyeron aclaraciones respecto al alcance de la entrega final, contextualizando las decisiones tomadas en función del número de integrantes del equipo.

Como parte de la estrategia de validación, se incorporaron nuevas pruebas automáticas mediante Firebase Test Lab y pruebas de reconocimiento utilizando Monkey Testing, lo cual permitió detectar comportamientos inesperados y garantizar mayor robustez del sistema.

Finalmente, se desplegó el backend del sistema en una instancia EC2 para habilitar pruebas en dispositivos físicos, verificando que la aplicación cumpliera con todos los requisitos funcionales antes de su entrega final.
