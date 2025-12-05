# Design Document - SIGEI Kubernetes Deployment

## Overview

Este documento describe el diseño para el despliegue del Sistema de Gestión Educativa Integral (SIGEI) en Kubernetes. La solución implementa una arquitectura de microservicios con 5 componentes principales: 1 frontend (React + Nginx) y 4 microservicios backend (Spring Boot), todos desplegados en un cluster de Kubernetes con manejo adecuado de recursos, secretos y networking.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Kubernetes Cluster"
        subgraph "sigei Namespace"
            subgraph "Frontend Tier"
                FE[Frontend Pod<br/>React + Nginx<br/>Port 80]
                FE_SVC[Frontend Service<br/>NodePort 30000]
            end
            
            subgraph "Backend Tier"
                US[Users Service<br/>Port 9083]
                IS[Institutions Service<br/>Port 9080]
                SS[Students Service<br/>Port 9081]
                ES[Enrollments Service<br/>Port 9082]
                
                US_SVC[Users Service<br/>ClusterIP]
                IS_SVC[Institutions Service<br/>ClusterIP]
                SS_SVC[Students Service<br/>ClusterIP]
                ES_SVC[Enrollments Service<br/>ClusterIP]
            end
            
            subgraph "Configuration"
                SEC[Secrets<br/>DB Credentials<br/>JWT Secret]
                CM[ConfigMaps<br/>App Configuration]
            end
        end
    end
    
    subgraph "External Services"
        MONGO[(MongoDB Atlas)]
        POSTGRES[(PostgreSQL Neon)]
    end
    
    USER[External Users] --> FE_SVC
    FE_SVC --> FE
    FE --> US_SVC
    FE --> IS_SVC
    FE --> SS_SVC
    FE --> ES_SVC
    
    US_SVC --> US
    IS_SVC --> IS
    SS_SVC --> SS
    ES_SVC --> ES
    
    US --> SEC
    IS --> SEC
    SS --> SEC
    ES --> SEC
    
    US --> MONGO
    IS --> MONGO
    SS --> MONGO
    ES --> POSTGRES
```

### Component Architecture

#### 1. Namespace Organization
- **Namespace**: `sigei`
- **Purpose**: Aislamiento lógico y organización de recursos
- **Benefits**: Separación de entornos, control de acceso, gestión de recursos

#### 2. Secret Management
- **MongoDB Secret**: Credenciales para MongoDB Atlas
- **PostgreSQL Secret**: Credenciales para Neon PostgreSQL
- **JWT Secret**: Clave secreta para tokens JWT
- **Encoding**: Base64 encoding para valores sensibles

#### 3. Service Architecture
- **Frontend Service**: NodePort para acceso externo
- **Backend Services**: ClusterIP para comunicación interna
- **Service Discovery**: DNS interno de Kubernetes para resolución de nombres

## Components and Interfaces

### 1. Namespace Resource
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: sigei
  labels:
    app: sigei
    environment: production
```

### 2. Secret Resources

#### MongoDB Secret
- **Name**: `mongodb-secret`
- **Data**: 
  - `mongodb-uri`: URI completa de conexión a MongoDB Atlas
  - `mongodb-database`: Nombre de la base de datos

#### PostgreSQL Secret
- **Name**: `postgresql-secret`
- **Data**:
  - `database-url`: URL de conexión R2DBC
  - `database-username`: Usuario de la base de datos
  - `database-password`: Contraseña de la base de datos

#### JWT Secret
- **Name**: `jwt-secret`
- **Data**:
  - `jwt-secret-key`: Clave secreta para JWT
  - `jwt-expiration`: Tiempo de expiración en milisegundos

### 3. Service Resources

#### Frontend Service
- **Type**: NodePort
- **Port**: 80 (container) → 30000 (node)
- **Purpose**: Acceso externo a la aplicación web

#### Backend Services
- **Type**: ClusterIP
- **Ports**: Mapeo directo de puertos de contenedor
- **Purpose**: Comunicación interna entre microservicios

### 4. Deployment Resources

#### Frontend Deployment
- **Image**: Custom build (React + Vite + Nginx)
- **Replicas**: 2 (para alta disponibilidad)
- **Resources**: 
  - Requests: 100m CPU, 128Mi memory
  - Limits: 500m CPU, 512Mi memory

#### Backend Deployments
- **Images**: Pre-built en Docker Hub (luisvalle1/sigei-*-service:latest)
- **Replicas**: 1 (escalable según demanda)
- **Resources**:
  - Requests: 200m CPU, 256Mi memory
  - Limits: 1000m CPU, 1Gi memory

## Data Models

### Environment Variables Configuration

#### Users Service
```yaml
env:
  - name: SERVER_PORT
    value: "9083"
  - name: SPRING_DATA_MONGODB_URI
    valueFrom:
      secretKeyRef:
        name: mongodb-secret
        key: mongodb-uri
  - name: SPRING_DATA_MONGODB_DATABASE
    valueFrom:
      secretKeyRef:
        name: mongodb-secret
        key: mongodb-database
```

#### Institutions Service
```yaml
env:
  - name: SERVER_PORT
    value: "9080"
  - name: USER_SERVICE_BASE_URL
    value: "http://users-service:9083/api/v1/users"
  - name: SPRING_DATA_MONGODB_URI
    valueFrom:
      secretKeyRef:
        name: mongodb-secret
        key: mongodb-uri
```

#### Students Service
```yaml
env:
  - name: SERVER_PORT
    value: "9081"
  - name: INSTITUTION_SERVICE_URL
    value: "http://institutions-service:9080/api/v1/institutions"
  - name: USER_SERVICE_URL
    value: "http://users-service:9083/api/v1/users"
```

#### Enrollments Service
```yaml
env:
  - name: SERVER_PORT
    value: "9082"
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef:
        name: postgresql-secret
        key: database-url
  - name: JWT_SECRET
    valueFrom:
      secretKeyRef:
        name: jwt-secret
        key: jwt-secret-key
```

#### Frontend
```yaml
env:
  - name: VITE_ENROLLMENT_API_URL
    value: "http://enrollments-service:9082/api/v1"
  - name: VITE_STUDENT_API_URL
    value: "http://students-service:9081"
  - name: VITE_INSTITUTION_API_URL
    value: "http://institutions-service:9080"
  - name: VITE_USERS_API_URL
    value: "http://users-service:9083"
```

## Error Handling

### 1. Health Checks
- **Liveness Probes**: Verifican si el contenedor está funcionando
- **Readiness Probes**: Verifican si el contenedor está listo para recibir tráfico
- **Startup Probes**: Verifican el inicio exitoso de aplicaciones lentas

### 2. Resource Management
- **Resource Requests**: Garantizan recursos mínimos
- **Resource Limits**: Previenen el consumo excesivo de recursos
- **Quality of Service**: Configuración para priorización de pods

### 3. Restart Policies
- **Always**: Reinicio automático en caso de falla
- **Rolling Updates**: Actualizaciones sin tiempo de inactividad
- **Rollback**: Capacidad de revertir a versiones anteriores

### 4. Network Policies (Opcional)
- **Ingress Rules**: Control de tráfico entrante
- **Egress Rules**: Control de tráfico saliente
- **Service Mesh**: Consideración futura para comunicación avanzada

## Testing Strategy

### 1. Deployment Testing
- **Dry Run**: Validación de manifiestos sin aplicar cambios
- **Resource Validation**: Verificación de sintaxis YAML
- **Dependency Testing**: Verificación de orden de despliegue

### 2. Connectivity Testing
- **Service Discovery**: Pruebas de resolución DNS
- **Port Forwarding**: Acceso local para testing
- **Inter-service Communication**: Verificación de comunicación entre microservicios

### 3. Load Testing
- **Resource Monitoring**: Monitoreo de CPU y memoria
- **Scaling Tests**: Pruebas de escalado horizontal
- **Performance Benchmarks**: Medición de rendimiento

### 4. Security Testing
- **Secret Access**: Verificación de acceso a secretos
- **Network Isolation**: Pruebas de aislamiento de red
- **RBAC Testing**: Verificación de permisos y roles

### 5. Disaster Recovery
- **Backup Procedures**: Procedimientos de respaldo
- **Recovery Testing**: Pruebas de recuperación
- **Failover Scenarios**: Escenarios de falla y recuperación