# 🔨 Instrucciones para Build de Backends

Guía paso a paso para crear las imágenes Docker de los microservicios backend.

## 📋 Requisitos Previos

- Java 17 o superior
- Maven 3.8 o superior
- Docker instalado y corriendo
- Cuenta en Docker Hub

## 🏗️ Estructura de Proyectos Backend

Asegúrate de tener esta estructura de directorios:

```
workspace/
├── vg-web-sigei/                    # Frontend (este proyecto)
├── vg-ms-enrollments/               # Enrollments Service
├── vg-ms-students/                  # Students Service
├── vg-ms-institution-management/    # Institutions Service
└── vg-ms-users-management/          # Users Service
```

## 📝 Paso 1: Crear Dockerfiles en cada Backend

### Para cada proyecto backend, crea un `Dockerfile` en la raíz:

#### Enrollments Service (vg-ms-enrollments/Dockerfile)

```dockerfile
FROM eclipse-temurin:17-jdk-alpine AS builder
RUN apk add --no-cache maven
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

FROM eclipse-temurin:17-jre-alpine
RUN apk add --no-cache curl
RUN addgroup -S spring && adduser -S spring -G spring
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
RUN chown -R spring:spring /app
USER spring:spring
EXPOSE 9082
ENV JAVA_OPTS="-Xms256m -Xmx512m"
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=5 \
  CMD curl -f http://localhost:9082/actuator/health || exit 1
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

#### Students Service (vg-ms-students/Dockerfile)

```dockerfile
FROM eclipse-temurin:17-jdk-alpine AS builder
RUN apk add --no-cache maven
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

FROM eclipse-temurin:17-jre-alpine
RUN apk add --no-cache curl
RUN addgroup -S spring && adduser -S spring -G spring
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
RUN chown -R spring:spring /app
USER spring:spring
EXPOSE 9081
ENV JAVA_OPTS="-Xms256m -Xmx512m"
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=5 \
  CMD curl -f http://localhost:9081/actuator/health || exit 1
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

#### Institutions Service (vg-ms-institution-management/Dockerfile)

```dockerfile
FROM eclipse-temurin:17-jdk-alpine AS builder
RUN apk add --no-cache maven
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

FROM eclipse-temurin:17-jre-alpine
RUN apk add --no-cache curl
RUN addgroup -S spring && adduser -S spring -G spring
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
RUN chown -R spring:spring /app
USER spring:spring
EXPOSE 9080
ENV JAVA_OPTS="-Xms256m -Xmx512m"
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=5 \
  CMD curl -f http://localhost:9080/actuator/health || exit 1
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

#### Users Service (vg-ms-users-management/Dockerfile)

```dockerfile
FROM eclipse-temurin:17-jdk-alpine AS builder
RUN apk add --no-cache maven
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

FROM eclipse-temurin:17-jre-alpine
RUN apk add --no-cache curl
RUN addgroup -S spring && adduser -S spring -G spring
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
RUN chown -R spring:spring /app
USER spring:spring
EXPOSE 9083
ENV JAVA_OPTS="-Xms256m -Xmx512m"
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=5 \
  CMD curl -f http://localhost:9083/actuator/health || exit 1
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

## 🔨 Paso 2: Build de Imágenes

### Opción A: Build Individual

```bash
# Enrollments Service
cd vg-ms-enrollments
docker build -t luisvalle1/sigei-enrollments-service:latest .
docker push luisvalle1/sigei-enrollments-service:latest

# Students Service
cd ../vg-ms-students
docker build -t luisvalle1/sigei-students-service:latest .
docker push luisvalle1/sigei-students-service:latest

# Institutions Service
cd ../vg-ms-institution-management
docker build -t luisvalle1/sigei-institutions-service:latest .
docker push luisvalle1/sigei-institutions-service:latest

# Users Service
cd ../vg-ms-users-management
docker build -t luisvalle1/sigei-users-service:latest .
docker push luisvalle1/sigei-users-service:latest
```

### Opción B: Script Automatizado

Crea un script `build-all-backends.sh` en el directorio workspace:

```bash
#!/bin/bash

set -e

DOCKER_USERNAME="luisvallegrande"
VERSION="latest"

echo "🔐 Login a Docker Hub..."
docker login

echo ""
echo "🏗️  Building Enrollments Service..."
cd vg-ms-enrollments
docker build -t ${DOCKER_USERNAME}/sigei-enrollments-service:${VERSION} .
docker push ${DOCKER_USERNAME}/sigei-enrollments-service:${VERSION}
cd ..

echo ""
echo "🏗️  Building Students Service..."
cd vg-ms-students
docker build -t ${DOCKER_USERNAME}/sigei-students-service:${VERSION} .
docker push ${DOCKER_USERNAME}/sigei-students-service:${VERSION}
cd ..

echo ""
echo "🏗️  Building Institutions Service..."
cd vg-ms-institution-management
docker build -t ${DOCKER_USERNAME}/sigei-institutions-service:${VERSION} .
docker push ${DOCKER_USERNAME}/sigei-institutions-service:${VERSION}
cd ..

echo ""
echo "🏗️  Building Users Service..."
cd vg-ms-users-management
docker build -t ${DOCKER_USERNAME}/sigei-users-service:${VERSION} .
docker push ${DOCKER_USERNAME}/sigei-users-service:${VERSION}
cd ..

echo ""
echo "✅ Todas las imágenes han sido creadas y subidas"
```

Ejecutar:
```bash
chmod +x build-all-backends.sh
./build-all-backends.sh
```

## 🧪 Paso 3: Verificar Imágenes

```bash
# Ver imágenes locales
docker images | grep sigei

# Verificar en Docker Hub
# Visita: https://hub.docker.com/u/luisvallegrande
```

## 🚀 Paso 4: Desplegar

Una vez que todas las imágenes estén en Docker Hub:

```bash
cd vg-web-sigei
./quick-start.sh
```

O manualmente:

```bash
docker-compose pull
docker-compose up -d
```

## 🔍 Troubleshooting

### Error: Maven no encuentra dependencias

```bash
# Limpiar cache de Maven
mvn clean install -U
```

### Error: Build falla por falta de memoria

```bash
# Aumentar memoria de Docker
# Docker Desktop > Settings > Resources > Memory: 4GB+
```

### Error: No se puede conectar a Docker Hub

```bash
# Login nuevamente
docker logout
docker login
```

### Error: Imagen muy grande

```bash
# Ver tamaño de imagen
docker images luisvallegrande/sigei-*

# Optimizar usando .dockerignore
# Agregar en cada proyecto backend:
echo "target/" >> .dockerignore
echo ".git/" >> .dockerignore
echo "*.log" >> .dockerignore
```

## 📊 Tamaños Esperados de Imágenes

| Servicio | Tamaño Aproximado |
|----------|-------------------|
| Enrollments | ~200-250 MB |
| Students | ~200-250 MB |
| Institutions | ~200-250 MB |
| Users | ~200-250 MB |
| Frontend | ~50-80 MB |

## 🔄 Actualización de Imágenes

Para actualizar una imagen:

```bash
# 1. Hacer cambios en el código
# 2. Rebuild la imagen
cd vg-ms-[service-name]
docker build -t luisvallegrande/sigei-[service-name]:latest .

# 3. Push a Docker Hub
docker push luisvallegrande/sigei-[service-name]:latest

# 4. Actualizar en producción
cd ../vg-web-sigei
docker-compose pull [service-name]
docker-compose up -d --no-deps [service-name]
```

## 📝 Notas Importantes

1. **Credenciales**: Nunca incluyas credenciales en las imágenes Docker
2. **Variables de Entorno**: Usa variables de entorno para configuración
3. **Health Checks**: Asegúrate de que los endpoints de health estén habilitados
4. **Logs**: Configura logging apropiado para producción
5. **Seguridad**: Escanea imágenes regularmente con `docker scan`

## 🆘 Soporte

Si encuentras problemas:
1. Verifica los logs: `docker logs [container-name]`
2. Revisa el Dockerfile
3. Verifica las variables de entorno
4. Consulta la documentación de Spring Boot

## ✅ Checklist Final

- [ ] Dockerfiles creados en todos los backends
- [ ] Imágenes construidas exitosamente
- [ ] Imágenes subidas a Docker Hub
- [ ] docker-compose.yml configurado
- [ ] Variables de entorno configuradas
- [ ] Health checks funcionando
- [ ] Servicios iniciando correctamente
- [ ] Frontend puede conectarse a backends
- [ ] Swagger UI accesible

¡Listo para desplegar! 🚀
