## 1. Caso de Negocio – Versión Final

### Sección 6. Viabilidad del Proyecto

**Análisis**

AthleteFuel fue desarrollado con una arquitectura serverless en AWS usando Lambda, API Gateway y DynamoDB, eliminando la necesidad de administrar servidores y permitiendo escalar automáticamente. El frontend fue creado con React 18 y Vite, desplegado en Amazon S3 y actualmente funcionando en producción.

El proyecto es viable:
- **Técnicamente:** por el uso de tecnologías modernas, autenticación JWT y correos con Resend API.
- **Operativamente:** puede ser administrado por una sola persona, permite que deportistas gestionen sus planes y que entrenadores supervisen múltiples usuarios, adaptándose a modelos B2C y B2B.

Aunque los costos aumentan con más usuarios, el modelo sigue siendo sostenible porque escala según el uso. Además, AthleteFuel ayuda a reducir lesiones, mejorar el seguimiento de suplementación y facilitar la gestión de clientes para entrenadores.

**Conclusión**

AthleteFuel es un proyecto técnica y operativamente viable gracias a su arquitectura serverless en AWS, que ofrece escalabilidad y bajos costos. El MVP ya está implementado y funcionando en producción, mientras que el análisis costo-beneficio demuestra que los costos iniciales son mínimos y el valor para los usuarios es alto, permitiendo que el proyecto tenga buenas condiciones para lanzarse al mercado y crecer de forma sostenible.

---

## 2. Resultados de Pruebas de Usabilidad

### Protocolo

- Se ejecutaron las **7 tareas** definidas en el protocolo del Sprint 2 sin modificaciones:
  - Registro e inicio de sesión
  - Creación de un plan de entrenamiento
  - Registro de un suplemento
  - Programación de una sesión en el calendario
  - Programación de una ingesta con múltiples horarios
  - Edición del perfil personal
  - Uso de la campana de notificaciones
- Se reclutaron participantes con perfil de **personas activas físicamente**, con edades entre 18–30 años y uso habitual de aplicaciones en celular o computador.
- Al finalizar cada sesión se realizó una **entrevista corta** con preguntas abiertas sobre claridad de la interfaz, facilidad de las tareas y satisfacción general.

### Resultados

- Durante cada sesión se registraron:
  - Tiempo empleado por tarea
  - Cantidad de errores o intentos fallidos
  - Puntuación de satisfacción (escala 1–5)
  - Observaciones cualitativas del moderador
- **Flujos con mayor dificultad:** programación de ingestas con múltiples horarios y primera interacción con el calendario.
- **Flujos sin dificultad:** registro e inicio de sesión, creación de entrenamientos.
- Se aplicaron **ajustes de interfaz** en los puntos de mayor fricción antes de la entrega final.
- Los casos de mayor complejidad fueron documentados como historias de usuario para un hipotético Sprint 4.

**Conclusión:** la aplicación es funcional e intuitiva para la mayoría de flujos, con oportunidades de mejora puntuales en la programación del calendario.

---