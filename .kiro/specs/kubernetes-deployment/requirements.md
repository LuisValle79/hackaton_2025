# Requirements Document

## Introduction

Este documento define los requerimientos para el despliegue del proyecto SIGEI (Sistema de Gestión Educativa Integral) en Kubernetes. El proyecto consiste en una arquitectura de microservicios con un frontend React y 4 microservicios backend Spring Boot que necesitan ser desplegados en un entorno Kubernetes con manejo adecuado de recursos, secretos, servicios y configuraciones.

## Requirements

### Requirement 1

**User Story:** Como DevOps engineer, quiero desplegar el sistema SIGEI en Kubernetes, para que la aplicación esté disponible de manera escalable y confiable en un entorno de contenedores orquestado.

#### Acceptance Criteria

1. WHEN se ejecute el despliegue THEN el sistema SHALL crear un namespace dedicado para SIGEI
2. WHEN se configuren los secretos THEN el sistema SHALL almacenar de forma segura las credenciales de base de datos y JWT
3. WHEN se desplieguen los servicios THEN cada microservicio SHALL tener su propio deployment y service
4. WHEN se configure el networking THEN los servicios SHALL poder comunicarse entre sí dentro del cluster

### Requirement 2

**User Story:** Como administrador del sistema, quiero que las configuraciones sensibles estén protegidas, para que las credenciales de base de datos y tokens no estén expuestos en texto plano.

#### Acceptance Criteria

1. WHEN se creen los secretos THEN el sistema SHALL almacenar las credenciales de MongoDB Atlas de forma encriptada
2. WHEN se creen los secretos THEN el sistema SHALL almacenar las credenciales de PostgreSQL (Neon) de forma encriptada
3. WHEN se creen los secretos THEN el sistema SHALL almacenar el JWT secret de forma segura
4. IF se accede a los secretos THEN solo los pods autorizados SHALL poder leer los valores

### Requirement 3

**User Story:** Como desarrollador, quiero que cada microservicio tenga su propio deployment, para que puedan escalarse y actualizarse independientemente.

#### Acceptance Criteria

1. WHEN se despliegue el frontend THEN SHALL tener su propio deployment con imagen de Nginx
2. WHEN se despliegue enrollments-service THEN SHALL tener su deployment con la imagen luisvalle1/sigei-enrollments-service:latest
3. WHEN se despliegue students-service THEN SHALL tener su deployment con la imagen luisvalle1/sigei-students-service:latest
4. WHEN se despliegue institutions-service THEN SHALL tener su deployment con la imagen luisvalle1/sigei-institutions-service:latest
5. WHEN se despliegue users-service THEN SHALL tener su deployment con la imagen luisvalle1/sigei-users-service:latest

### Requirement 4

**User Story:** Como usuario final, quiero acceder a la aplicación a través de servicios Kubernetes, para que la aplicación esté disponible de manera confiable.

#### Acceptance Criteria

1. WHEN se creen los servicios THEN cada microservicio SHALL tener un ClusterIP service para comunicación interna
2. WHEN se cree el servicio frontend THEN SHALL tener un NodePort o LoadBalancer service para acceso externo
3. WHEN se configuren los puertos THEN SHALL mapear correctamente los puertos de contenedor a los puertos de servicio
4. IF se realiza port-forwarding THEN SHALL permitir acceso local a los servicios para testing

### Requirement 5

**User Story:** Como DevOps engineer, quiero configurar variables de entorno apropiadas, para que los microservicios puedan conectarse entre sí y a las bases de datos externas.

#### Acceptance Criteria

1. WHEN se configuren las variables de entorno THEN SHALL incluir las URLs de servicios internos de Kubernetes
2. WHEN se configuren las variables de entorno THEN SHALL referenciar los secretos para credenciales sensibles
3. WHEN se configuren las variables de entorno THEN SHALL incluir configuraciones específicas de cada microservicio
4. IF se actualiza una configuración THEN SHALL aplicarse sin necesidad de reconstruir la imagen

### Requirement 6

**User Story:** Como administrador del sistema, quiero que los recursos estén correctamente dimensionados, para que el sistema funcione eficientemente sin desperdiciar recursos.

#### Acceptance Criteria

1. WHEN se definan los recursos THEN cada deployment SHALL tener requests y limits de CPU y memoria apropiados
2. WHEN se configure el scaling THEN SHALL permitir escalado horizontal de los microservicios
3. WHEN se monitoree el sistema THEN SHALL incluir health checks y readiness probes
4. IF hay problemas de recursos THEN el sistema SHALL reiniciar automáticamente los pods problemáticos