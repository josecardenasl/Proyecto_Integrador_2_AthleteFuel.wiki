# Proyecto Integrador 2 — Documento Maestro Sprint 2

---

## ⚠️ Notas Importantes

- Por cada sprint es necesario tener un repositorio de las ceremonias hechas al interior del equipo, con sus respectivas evidencias *(grabaciones, fotos, actas de reuniones)*. Estas evidencias tendrán un peso en la rúbrica de evaluación.
- En este documento se enuncian los contenidos de cada entrega, pero no serán documentos en Word, sino que serán **secciones dentro de una Wiki** *(o su elemento homólogo en la herramienta de gestión del proyecto en la que se esté trabajando)*.
- En cada entrega hay una presentación, y cada presentación tiene contenidos asociados.
- La sustentación de cada entrega es de **carácter obligatorio**. Si un integrante no asiste a la sustentación, tendrá una nota **0.0** en el Sprint.
- Este documento estará disponible en Interactiva y en Teams.

---

## Entrega Sprint 2

> En este Sprint nos centramos en **iterar y mejorar la implementación del producto**. SE ESPERAN AVANCES SUBSTANCIALES A NIVEL DE DESARROLLO.

> ⚠️ Recuerden que todo esto debe diligenciarse en la plataforma de gestión de proyectos. **NO se recibe un documento por aparte; SOLO SE REVISA LA HERRAMIENTA DE GESTIÓN DE PROYECTOS.**

### Entregables

- ✔️ Producto Software con la funcionalidad comprometida para el **Sprint 2**
- ✔️ Actualización de los documentos de las entregas pasadas *(solo si se considera necesario)*
- ✔️ Backlog al día *(¡Es necesario cerrar los Sprints!)*
- ✔️ Evidencias de las ceremonias
- ✔️ Segunda versión del Caso de Negocio
- ✔️ Casos de Prueba diseñados y ejecutados para el **Sprint 2**
- ✔️ Pruebas Automáticas de Software
- ✔️ Protocolo para las Pruebas de Usabilidad
- ✔️ Sustentación *(hay sustentación para los clientes y para los profesores)*

### Pesos en la Nota

| Entregable | Peso en la nota |
| --- | --- |
| Caso de Negocio | 20 |
| Pruebas Automáticas de Software | 20 |
| Protocolo Pruebas de Usabilidad | 10 |
| Desarrollo MVP V2 | 30 |
| Presentación | 20 |

---

## 4. Finanzas — Segunda versión del Caso de Negocio

> Para el trabajo del Caso de Negocio, deben actualizar en la Wiki el documento con la estructura que se detalla en el *"Esquema del Caso de Negocio"*. Para la entrega del **Sprint 2** sólo deben desarrollar las siguientes secciones de dicho documento.

### 4.1 Presupuesto Pre-Operación

Elabore un presupuesto global para la ejecución del proyecto, considerando una tabla como la que se muestra a continuación. Pueden agregar, eliminar, modificar o desglosar los campos de la tabla a su conveniencia.

| RUBROS | UNIDAD | COSTO UNITARIO (COP) | CANTIDAD | SUBTOTAL (COP) |
| --- | --- | --- | --- | --- |
| **PERSONAL** | | | | |
| Desarrollador Full-Stack | Persona/mes | $1.800.000 | 4 personas × 4 meses | $28.800.000 |
| Scrum Master / Product Owner | Persona/mes | $1.800.000 | 1 persona × 4 meses | $7.200.000 |
| **EQUIPOS** | | | | |
| Portátil de desarrollo | Unidad | $3.500.000 | 4 | $14.000.000 |
| Acceso a internet | Mes | $80.000 | 4 personas × 4 meses | $1.280.000 |
| **LICENCIAS Y ACTIVOS DIGITALES** | | | | |
| AWS (Lambda, DynamoDB, API Gateway) | Mes | $150.000 | 4 meses | $600.000 |
| Dominio web (.com) | Año | $80.000 | 1 | $80.000 |
| Resend (servicio de email) | Mes | $0 (free tier) | 4 meses | $0 |
| Herramienta de gestión (Jira/GitHub) | Mes | $0 (plan gratuito) | 4 meses | $0 |
| **TRANSPORTE** | | | | |
| Desplazamientos a reuniones presenciales | Viaje/persona | $8.000 | 5 personas × 8 reuniones | $320.000 |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | | | | |
| Registro de marca ante SIC | Trámite | $1.800.000 | 1 | $1.800.000 |
| **PUBLICIDAD** | | | | |
| Campaña en redes sociales (lanzamiento) | Global | $500.000 | 1 | $500.000 |
| Diseño de material gráfico | Global | $300.000 | 1 | $300.000 |
| **TOTAL** | | | | **$54.880.000** |

> Una vez completada la anterior tabla, tendrá el presupuesto de lo que costaría desarrollar el producto o servicio para llevarlo al mercado; es allí cuando comienza la operación.

---

### 4.2 Presupuesto de la Operación

Una vez establecido el presupuesto para desarrollar el producto o servicio, procedemos a presupuestar el costo de su distribución, venta y uso.

#### Costos Fijos

> Costos que se mantienen independientes del número de productos o clientes. Valor aproximado mensual:

| Rubro | Valor mensual (COP) |
| --- | --- |
| AWS (Lambda, DynamoDB, API Gateway — plan base) | $150.000 |
| Dominio y hosting (amortizado mensual) | $7.000 |
| Mantenimiento y actualizaciones de software | $500.000 |
| Soporte técnico (1 desarrollador part-time) | $900.000 |
| Herramientas de monitoreo (CloudWatch) | $50.000 |
| **Total costos fijos** | **$1.607.000** |

#### Costos Variables

> Costos asociados a la cantidad de productos o clientes activos:

| Rubro | Valor por usuario o cliente |
| --- | --- |
| Costo adicional de DynamoDB (lecturas/escrituras) | $200 COP/usuario activo/mes |
| Almacenamiento de datos de usuario | $50 COP/usuario activo/mes |
| Envío de correos transaccionales (Resend) | $30 COP/correo enviado |
| Ancho de banda API Gateway | $100 COP/1.000 peticiones |

---

## 5. Riesgos

### 5.1 Inventario de Riesgos

Identifique los posibles riesgos asociados al desarrollo y operación del proyecto:

| Código | Riesgo | Descripción |
| --- | --- | --- |
| R1 | Interrupción del servicio AWS | Caída de AWS Lambda o DynamoDB que deje la app inaccesible para los usuarios. |
| R2 | Brecha de seguridad en datos de usuario | Exposición de contraseñas o tokens JWT por mala configuración de la API o de DynamoDB. |
| R3 | Sobrecosto inesperado en AWS | Consumo excesivo de recursos (Lambda, DynamoDB) que genere costos fuera del presupuesto estimado. |
| R4 | Baja adopción por parte de los usuarios | Los usuarios no registran continuamente sus entrenamientos o suplementos, dejando la app sin uso real. |
| R5 | Fallo en el servicio de email (Resend) | El servicio de recuperación de contraseña queda inoperativo si Resend presenta fallos o se supera el plan gratuito. |
| R6 | Pérdida o corrupción de datos en DynamoDB | Eliminación accidental de registros (workouts, suplementos, usuarios) sin posibilidad de recuperación. |
| R7 | Conflictos de integración frontend-backend | Cambios en los endpoints de la API rompen el frontend React sin pasar por revisión. |
| R8 | Cambios en requerimientos por parte del cliente | El cliente modifica funcionalidades clave durante el sprint, generando retrabajo y retrasos. |
| R9 | Deuda técnica acumulada | Falta de pruebas automáticas provoca regresiones al agregar nuevas funcionalidades. |
| R10 | Exposición de credenciales en el repositorio | API keys de AWS o Resend subidas accidentalmente al repositorio público de GitHub. |

---

### 5.2 Matriz de Probabilidad e Impacto

Ubíquelos en la matriz de probabilidad e impacto:

| PROBABILIDAD \ IMPACTO | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
| --- | --- | --- | --- | --- | --- |
| **Seguro** | Riesgo Mínimo | Riesgo Bajo | Riesgo Alto | Riesgo Extremo | Riesgo Extremo |
| **Muy Probable** | Riesgo Mínimo | Riesgo Bajo — **R8** | Riesgo Moderado — **R7, R9** | Riesgo Moderado | Riesgo Extremo |
| **Posible** | Riesgo Mínimo | Riesgo Bajo — **R4, R5** | Riesgo Moderado — **R3** | Riesgo Moderado — **R2** | Riesgo Alto |
| **Poco Probable** | Riesgo Mínimo | Riesgo Bajo | Riesgo Bajo — **R6** | Riesgo Moderado — **R1** | Riesgo Alto — **R10** |
| **Raro** | Riesgo Mínimo | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Alto |

**Clasificación de riesgos:**

| Código | Probabilidad | Impacto | Nivel de Riesgo |
| --- | --- | --- | --- |
| R1 | Poco Probable | Crítico | 🟡 Riesgo Moderado |
| R2 | Posible | Crítico | 🟡 Riesgo Moderado |
| R3 | Posible | Moderado | 🟡 Riesgo Moderado |
| R4 | Posible | Marginal | 🟢 Riesgo Bajo |
| R5 | Posible | Marginal | 🟢 Riesgo Bajo |
| R6 | Poco Probable | Moderado | 🟢 Riesgo Bajo |
| R7 | Muy Probable | Moderado | 🟡 Riesgo Moderado |
| R8 | Muy Probable | Marginal | 🟢 Riesgo Bajo |
| R9 | Muy Probable | Moderado | 🟡 Riesgo Moderado |
| R10 | Raro | Catastrófico | 🟠 Riesgo Alto |

---

### 5.3 Matriz RACI

Use la matriz RACI *(R: Responsible, A: Accountable, C: Consulted, I: Informed)* para establecer el nivel de involucramiento de las personas en el proyecto; incluido el Product Owner.

| Actividad de gestión de riesgos | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Desarrolladores | Stakeholder |
| --- | --- | --- | --- | --- | --- |
| 1. Identificar riesgos | A | R | C | C | I |
| 2. Analizar probabilidad e impacto | I | A | R | C | I |
| 3. Diseñar estrategias de mitigación | A | C | R | C | I |
| 4. Implementar controles técnicos (seguridad, backups) | I | A | R | R | I |
| 5. Monitorear riesgos durante el sprint | C | R | C | C | I |
| 6. Reportar ocurrencia de un riesgo | I | R | A | C | I |
| 7. Actualizar el inventario de riesgos | A | R | C | I | I |

---

### 5.4 Estrategias de Mitigación

Después de identificar y analizar los riesgos, se plantea al menos una estrategia para mitigar o contener cada uno de ellos. Dichas estrategias deben ser coherentes con los responsables, pertinentes a la probabilidad y efectivas frente al impacto.

| Cód. | Riesgo | Estrategia de mitigación |
| --- | --- | --- |
| R1 | Interrupción AWS | Configurar alertas en AWS CloudWatch. Documentar plan de comunicación para notificar a usuarios. Aprovechar la redundancia multi-AZ de DynamoDB. |
| R2 | Brecha de seguridad | Hashear contraseñas con bcrypt (ya implementado). Usar variables de entorno para secrets. Validar y sanitizar inputs en las lambdas. Expiración de tokens JWT en 1h. |
| R3 | Sobrecosto AWS | Configurar alertas de facturación en AWS Budgets (umbral $20 USD). Usar modo PAY_PER_REQUEST de DynamoDB. |
| R4 | Baja adopción | Iterar diseño UX con pruebas de usabilidad (Sprint 3). Implementar notificaciones de recordatorio para registro diario. |
| R5 | Fallo email Resend | Controlar cantidad de correos para no superar el plan gratuito. Mostrar mensaje de error claro al usuario si el correo no puede enviarse. |
| R6 | Pérdida de datos | Habilitar Point-in-Time Recovery (PITR) en DynamoDB para recuperación ante eliminaciones accidentales. |
| R7 | Conflictos integración | Exigir pruebas automáticas de integración y revisión de PR antes de merge a main. Mantener contrato de API documentado (rutas, métodos, cuerpos). |
| R8 | Cambio de requerimientos | Acordar Sprint Goal con el cliente al inicio de cada sprint y congelar el backlog comprometido durante el sprint. |
| R9 | Deuda técnica | Cobertura mínima de pruebas automáticas (happy path + flujo alternativo) por funcionalidad, ejecutadas en cada PR. |
| R10 | Exposición de credenciales | Agregar `.env` al `.gitignore`. Rotar inmediatamente cualquier key expuesta. Usar AWS Secrets Manager o variables de entorno del serverless framework. |

---

## Protocolo Pruebas de Usabilidad

> ⚠️ **OJO:** Solo se deben **planear** las pruebas; la ejecución de estas se realizará durante el **Sprint 3**.

Planear las pruebas de usabilidad con los usuarios finales que van a utilizar el sistema, usando como referencia el *"Protocolo de Pruebas de Usabilidad"*.

| Componente | Detalle |
| --- | --- |
| **Tareas** | ¿Las tareas de programación de suplementos y entrenamientos están redactadas de forma clara? ¿Las tareas representan flujos reales que hacen los deportistas? |
| **Hipótesis** | H1: Los usuarios pueden agendar suplementos en menos de 2 minutos. H2: La programación de entrenamientos es más intuitiva que registrar manualmente. H3: El calendario visual ayuda a entender los horarios agendados. |
| **Preguntas de Investigación** | ¿Encuentran fácilmente dónde agendar consumo de suplementos? ¿Entienden cómo programar entrenamientos recurrentes? ¿El calendario muestra claramente los suplementos y entrenamientos agendados? |
| **Criterios de Éxito (Medibles)** | Tiempo promedio para agendar suplemento: < 2 minutos. Tasa de éxito en primera intento: > 80%. Satisfacción con calendario: ≥ 4/5 estrellas. |

---

## Pruebas Automáticas de Software

El proyecto debe tener una estrategia de pruebas automáticas que garanticen la calidad y el buen funcionamiento de la aplicación.

> ⚠️ **Todas las funcionalidades entregadas deben estar cubiertas por al menos dos pruebas automáticas**: una para el *happy path* y otra para un flujo alternativo.

### Estrategia de Pruebas

| Funcionalidad | Tipo de Prueba | Justificación |
| --- | --- | --- |
| Registro y Login | Unitaria + Integración | Validar creación de usuario, hashing de contraseña, generación de JWT. |
| Crear/Editar Entrenamientos | Integración | Verificar almacenamiento en DynamoDB con timestamp y userId correcto. |
| Crear/Agendar Suplementos | Integración | Validar que se registren suplementos y horarios de consumo correctamente. |
| Obtener Historial (GET) | Integración | Confirmar que se retornan solo datos del usuario autenticado, ordenados por fecha. |
| Manejo de Errores | Integración | Asegurar que JWT inválido retorne 401, fallos de BD retornen 500 apropiados. |

> Las pruebas automáticas **no reemplazan** las pruebas manuales; las complementan y permiten que las manuales se enfoquen en aspectos más humanos como la usabilidad.

### Extras

- Corregir los elementos detectados en el **Sprint 1** por las herramientas de análisis estático de código.
- Ejecutar las pruebas automáticas en cada *pull request* y evitar un *merge* si las pruebas fallan.
- Llevar un control sobre el *coverage* del código.

---

## Desarrollo de Código — MVP V2

> **Entregable:** Un desarrollo funcional mínimo viable (MVP) que contenga las funcionalidades de la solución planeadas en el Sprint 2 en el repositorio.

### Funcionalidades Comprometidas

| Funcionalidad | Verificación |
| --- | --- |
| Autenticación (Register / Login / JWT) | Endpoints funcionan, contraseñas hasheadas, tokens válidos por 24h |
| Gestión de Entrenamientos | CRUD completo, sincronización con calendario frontend |
| Gestión de Suplementos | CRUD completo, agendamiento de consumo |
| Vista de Calendario | Muestra entrenamientos y suplementos por día |
| Recuperación de Contraseña | Email vía Resend, reset con link temporal |

### Gestión Técnica del Desarrollo

- Git con commits descriptivos y PRs antes de merge a `main`.
- Estructura: `/lambdas` por módulo, `/services`, `/utils`.
- `.env` en `.gitignore` — **no se deben commitear credenciales**.
- README actualizado en backend y frontend.

---

## Sustentación

### Para el Cliente

Estructura sugerida tipo *pitch*:

1. **Problema:** Deportistas sin control centralizado de entrenamientos y suplementos.
2. **Solución:** AthleteFuel — plataforma intuitiva y accesible.
3. **Demo:** Registro → crear entrenamiento → agendar suplemento → ver historial en calendario.
4. **Deudas:** Mencionar cualquier funcionalidad comprometida no entregada y próximos pasos (Sprint 3).

### Para el Profesor

| Área | Descripción |
| --- | --- |
| **Desarrollo de Código** | Demo en vivo: autenticación, workouts, suplementos, calendario. Explicar integración backend-frontend y DynamoDB. |
| **Caso de Negocio** | Presupuestos pre-operacional y operacional. Riesgos en matriz de impacto con estrategias de mitigación. |
| **Protocolo Pruebas de Usabilidad** | Protocolo planeado: objetivos, tareas, hipótesis, preguntas, métricas, perfiles de participantes. |
| **Pruebas Automáticas de Software** | Ejecución de suite de tests, cobertura de código. Demo de happy path + flujo alternativo. |

