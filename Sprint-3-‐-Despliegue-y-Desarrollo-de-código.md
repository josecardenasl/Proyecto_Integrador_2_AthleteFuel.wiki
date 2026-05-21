## 4. Despliegue de la Aplicación

### Infraestructura

- La aplicación está desplegada en **AWS**.
- El backend corre sobre **31 funciones Lambda** expuestas mediante API Gateway.
- El frontend está alojado en un **bucket de Amazon S3** con hosting estático habilitado.

### Proceso de Despliegue

- El backend se gestiona con **Serverless Framework** mediante el comando `serverless deploy`, lo que permite replicar o actualizar toda la infraestructura (Lambdas, API Gateway, DynamoDB) con un solo comando.
- El frontend se empaqueta con **Vite** (`npm run build`) y se sube al bucket S3.
- Ambos procesos son repetibles, versionables en el repositorio y no dependen de configuración manual en la consola de AWS.

### Accesibilidad

- La aplicación es accesible públicamente desde cualquier navegador a través de la URL del bucket S3, sin necesidad de VPN, instalación de software ni configuración adicional.

### Documentación de Arquitectura

- En la Wiki se documenta la arquitectura completa: `S3 → API Gateway → Lambda → DynamoDB`
- Se incluyen prerrequisitos, comandos exactos para desplegar backend y frontend, y el enlace a la aplicación en producción.
- El mismo enlace está incluido en el README del repositorio.

---

## 5. Desarrollo de Código – Sprint 3

### Cumplimiento Funcional

En el Sprint 3 se implementaron y dejaron operativas todas las historias de usuario comprometidas:

- Perfil de usuario con datos físicos y objetivos personales
- Sistema de recordatorios y notificaciones para entrenamientos e ingestas
- Panel de administrador para gestionar usuarios y asignar planes
- Log de actividad del sistema
- Edición directa de sesiones e ingestas desde el calendario

### Gestión Técnica

- Se utilizó **Git** para el control de versiones durante los tres sprints, con commits que reflejan el progreso incremental del desarrollo.
- El repositorio está alojado en **GitHub** y contiene el historial completo desde el Sprint 0 hasta el Sprint 3.
- El repositorio contiene la totalidad del código del MVP organizado en dos carpetas principales:
  - `backend/` — 31 funciones Lambda, configuración de infraestructura en `serverless.yml` y scripts de inicialización.
  - `frontend/` — proyecto React + Vite incluyendo páginas, componentes, servicios y estilos.
- El código es suficiente para replicar y desplegar el proyecto completo desde cero.
