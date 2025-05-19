# Diagramas de Arquitectura

| Componentes | Contexto  | Paquetes | Dominio |
|----------|---------|----------|---------
![Modelo_Componentes_Vinilos drawio](https://github.com/user-attachments/assets/4aa36a4e-3633-402f-8682-0756881d4939)| ![Modelo_Contexto_Vinilos drawio](https://github.com/user-attachments/assets/2d32ac33-cf54-4d20-bfc6-aed7586fa71c) |![Modelo_Paquetes_Vinilos drawio](https://github.com/user-attachments/assets/4f82eb30-c397-4711-847e-c1efef29ecce)| ![Modelo_Clases_Vinilos drawio](https://github.com/user-attachments/assets/73c23c0b-2693-4dc4-9f71-c913a10ac104)| 

# Estrategia de Pruebas

[Estrategia de Pruebas Vinilos - Sprint 3.pdf](https://github.com/user-attachments/files/20275824/Estrategia.de.Pruebas.Vinilos.-.Sprint.3.pdf)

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

# Bitácora Semana 7

Durante la séptima semana se llevó a cabo el cierre del Sprint 2, lo cual incluyó una retrospectiva detallada, así como un análisis de la estimación y la velocidad alcanzada en comparación con lo planificado. Esta revisión permitió identificar avances sostenidos en la eficiencia del desarrollo, así como ajustar nuevamente las proyecciones para los siguientes sprints, reforzando el enfoque en la entrega de valor continuo.

Como parte del compromiso con la calidad del producto, se ajustó la estrategia de pruebas para incorporar nuevas dimensiones: las pruebas de reconocimiento y accesibilidad. Esta decisión respondió tanto a lineamientos de buenas prácticas como a la necesidad de ofrecer una aplicación más inclusiva y usable para distintos perfiles de usuario.

Posteriormente, se dio inicio al trabajo específico sobre la accesibilidad de la aplicación. Para ello, se utilizaron herramientas como Accessibility Scanner, TalkBack y el Code Inspector de Android Studio. Estas pruebas permitieron evaluar el cumplimiento de estándares de accesibilidad y detectar barreras que podrían afectar la experiencia de usuarios con necesidades específicas.

A partir de los hallazgos identificados durante esta fase de evaluación, se comenzó a trabajar en una serie de mejoras dirigidas a resolver los problemas detectados. Estas incluyen ajustes en la estructura del layout, etiquetado de componentes, mejoras en el contraste de colores y una navegación más fluida.

