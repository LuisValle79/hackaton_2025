# 🐳 SIGEI - Despliegue con Docker

Guía completa para dockerizar y desplegar el Sistema de Gestión Educativa Integral (SIGEI) con todos sus microservicios.

## 📋 Tabla de Contenidos

- [Requisitos Previos](#requisitos-previos)
- [Arquitectura](#arquitectura)
- [Estructura de Archivos](#estructura-de-archivos)
- [Build de Imágenes](#build-de-imágenes)
- [Despliegue](#despliegue)
- [Configuración](#configuración)
- [Monitoreo](#monitoreo)
- [Troubleshooting](#troubleshooting)

## 🔧 Requisitos Previos

### Software Necesario

- **Docker**: >= 20.10.0
- **Docker Compose**: >= 2.0.0
- **Node.js**: >= 18.0.0 (para desarrollo local)
- **Java**: >= 17 (para build de backends)
- **Maven**: >= 3.8.0 (para build de backends)

### Verificar Instalación

```bash
docker --version
docker-compose --version
node --version
java --version
mvn --version
```

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│                         FRONTEND                             │
│                    React + Vite + Nginx                      │
│                      Puerto: 3000                            │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┬──────────────┐
        │              │               │              │
┌───────▼──────┐ ┌────▼─────┐ ┌──────▼──────┐ ┌────▼─────┐
│ Enrollments  │ │ Students │ │Institutions │ │  Users   │
│   Service    │ │ Service  │ │  Service    │ │ Service  │
│  Port: 9082  │ │Port: 9081│ │ Port: 9080  │ │Port: 9083│
└──────┬───────┘ └────┬─────┘ └──────┬──────┘ └────┬─────┘
       │              │               │              │
┌──────▼──────────────▼───────────────▼──────────────▼─────┐
│                    DATABASES                              │
│  PostgreSQL (Neon) + MongoDB Atlas                        │
└───────────────────────────────────────────────────────────┘
```

## 📁 Estructura de Archivos

```
sigei-frontend/
├── Dockerfile                          # Dockerfile del frontend
├── nginx.conf                          # Configuración de Nginx
├── docker-compose.yml                  # Orquestación de servicios
├── .dockerignore                       # Archivos a ignorar
├── build-and-push.sh                   # Script de build y push
├── deploy.sh                           # Script de despliegue
├── DOCKER-DEPLOYMENT.md               # Esta guía
└── backend-dockerfiles/               # Dockerfiles de backends
    ├── Dockerfile.enrollments
    ├── Dockerfile.students
    ├── Dockerfile.institutions
    └── Dockerfile.users
```

## 🔨 Build de Imágenes

### Opción 1: Build Automático (Recomendado)

```bash
# Dar permisos de ejecución
chmod +x build-and-push.sh

# Ejecutar script
./build-and-push.sh
```

Este script:
1. Hace login en Docker Hub
2. Construye la imagen del frontend
3. Construye las imágenes de los backends
4. Sube todas las imágenes a Docker Hub

### Opción 2: Build Manual

#### Frontend

```bash
# Build
docker build -t luisvallegrande/sigei-frontend:latest .

# Push
docker push luisvallegrande/sigei-frontend:latest
```

#### Backend - Enrollments Service

```bash
cd ../vg-ms-enrollments
docker build -t luisvallegrande/sigei-enrollments-service:latest .
docker push luisvallegrande/sigei-enrollments-service:latest
```

#### Backend - Students Service

```bash
cd ../vg-ms-students
docker build -t luisvallegrande/sigei-students-service:latest .
docker push luisvallegrande/sigei-students-service:latest
```

#### Backend - Institutions Service

```bash
cd ../vg-ms-institution-management
docker build -t luisvallegrande/sigei-institutions-service:latest .
docker push luisvallegrande/sigei-institutions-service:latest
```

#### Backend - Users Service

```bash
cd ../vg-ms-users-management
docker build -t luisvallegrande/sigei-users-service:latest .
docker push luisvallegrande/sigei-users-service:latest
```

## 🚀 Despliegue

### Opción 1: Script de Despliegue (Recomendado)

```bash
# Dar permisos de ejecución
chmod +x deploy.sh

# Ejecutar script
./deploy.sh
```

Opciones disponibles:
1. **Iniciar todos los servicios**
2. **Detener todos los servicios**
3. **Reiniciar todos los servicios**
4. **Ver logs de todos los servicios**
5. **Ver estado de los servicios**
6. **Limpiar contenedores y volúmenes**
7. **Pull de imágenes actualizadas**

### Opción 2: Comandos Docker Compose

#### Iniciar Servicios

```bash
docker-compose up -d
```

#### Ver Logs

```bash
# Todos los servicios
docker-compose logs -f

# Servicio específico
docker-compose logs -f frontend
docker-compose logs -f enrollments-service
docker-compose logs -f students-service
```

#### Ver Estado

```bash
docker-compose ps
```

#### Detener Servicios

```bash
docker-compose down
```

#### Reiniciar Servicios

```bash
docker-compose restart
```

#### Actualizar Servicios

```bash
# Pull de imágenes actualizadas
docker-compose pull

# Recrear contenedores
docker-compose up -d --force-recreate
```

## ⚙️ Configuración

### Variables de Entorno

Las variables de entorno están configuradas en `docker-compose.yml`. Puedes modificarlas según tus necesidades:

#### Frontend

```yaml
environment:
  - VITE_ENROLLMENT_API_URL=http://enrollments-service:9082/api/v1
  - VITE_STUDENT_API_URL=http://students-service:9081
  - VITE_INSTITUTION_API_URL=http://institutions-service:9080
  - VITE_USERS_API_URL=http://users-service:9083
```

#### Enrollments Service

```yaml
environment:
  - DATABASE_URL=r2dbc:postgresql://...
  - DATABASE_USERNAME=neondb_owner
  - DATABASE_PASSWORD=npg_BdEqAejx5I4s
  - STUDENT_SERVICE_URL=http://students-service:9081
  - INSTITUTION_SERVICE_URL=http://institutions-service:9080
```

#### MongoDB Services (Students, Institutions, Users)

```yaml
environment:
  - SPRING_DATA_MONGODB_URI=mongodb+srv://...
  - SPRING_DATA_MONGODB_DATABASE=SIGEI
```

### Puertos Expuestos

| Servicio | Puerto | URL |
|----------|--------|-----|
| Frontend | 3000 | http://localhost:3000 |
| Enrollments | 9082 | http://localhost:9082 |
| Students | 9081 | http://localhost:9081 |
| Institutions | 9080 | http://localhost:9080 |
| Users | 9083 | http://localhost:9083 |

### Swagger UI

| Servicio | URL |
|----------|-----|
| Students | http://localhost:9081/swagger-ui/index.html |
| Institutions | http://localhost:9080/swagger-ui.html |
| Users | http://localhost:9083/swagger-ui/index.html |

## 📊 Monitoreo

### Health Checks

Todos los servicios tienen health checks configurados:

```bash
# Ver estado de salud
docker-compose ps

# Inspeccionar health check de un servicio
docker inspect --format='{{json .State.Health}}' sigei-enrollments-service | jq
```

### Logs en Tiempo Real

```bash
# Todos los servicios
docker-compose logs -f

# Servicio específico
docker-compose logs -f enrollments-service

# Últimas 100 líneas
docker-compose logs --tail=100 students-service
```

### Recursos del Sistema

```bash
# Ver uso de recursos
docker stats

# Ver uso de disco
docker system df
```

## 🔍 Troubleshooting

### Problema: Contenedor no inicia

```bash
# Ver logs del contenedor
docker-compose logs [service-name]

# Ver eventos del contenedor
docker events --filter container=[container-id]

# Inspeccionar contenedor
docker inspect [container-name]
```

### Problema: Error de conexión entre servicios

1. Verificar que todos los servicios estén en la misma red:
```bash
docker network inspect sigei-network
```

2. Verificar conectividad:
```bash
docker exec sigei-frontend ping enrollments-service
```

### Problema: Base de datos no conecta

1. Verificar variables de entorno:
```bash
docker exec sigei-enrollments-service env | grep DATABASE
```

2. Verificar conectividad a base de datos externa:
```bash
docker exec sigei-enrollments-service curl -v [database-url]
```

### Problema: Puerto ya en uso

```bash
# Ver qué proceso usa el puerto
lsof -i :3000
lsof -i :9082

# Matar proceso
kill -9 [PID]

# O cambiar puerto en docker-compose.yml
```

### Limpiar Todo y Empezar de Nuevo

```bash
# Detener y eliminar todo
docker-compose down -v

# Limpiar sistema Docker
docker system prune -a --volumes

# Volver a iniciar
docker-compose up -d
```

## 🔐 Seguridad

### Mejores Prácticas

1. **No exponer credenciales**: Usa variables de entorno o Docker secrets
2. **Actualizar imágenes**: Mantén las imágenes base actualizadas
3. **Escanear vulnerabilidades**: 
```bash
docker scan luisvallegrande/sigei-frontend:latest
```
4. **Limitar recursos**: Configura límites de CPU y memoria en docker-compose.yml

### Ejemplo de Límites de Recursos

```yaml
services:
  frontend:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M
```

## 📝 Notas Adicionales

### Desarrollo Local vs Producción

Para desarrollo local, puedes usar:
```bash
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up
```

### Backup de Datos

```bash
# Backup de volúmenes
docker run --rm -v sigei_data:/data -v $(pwd):/backup alpine tar czf /backup/sigei-backup.tar.gz /data
```

### Actualización de Servicios

```bash
# Pull de nuevas imágenes
docker-compose pull

# Recrear solo servicios actualizados
docker-compose up -d --no-deps --build [service-name]
```

## 🆘 Soporte

Para problemas o preguntas:
- Revisar logs: `docker-compose logs -f`
- Verificar estado: `docker-compose ps`
- Consultar documentación de Docker: https://docs.docker.com/

## 📄 Licencia

Este proyecto es parte del Sistema de Gestión Educativa Integral (SIGEI).
