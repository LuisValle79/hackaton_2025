# Docker Hub Images Verification

## Imágenes Requeridas para SIGEI

Las siguientes imágenes deben estar disponibles públicamente en Docker Hub:

### Backend Services
1. **Users Service**
   - Imagen: `luisvalle1/sigei-users-service:latest`
   - Puerto: 9083
   - Base de datos: MongoDB Atlas

2. **Institutions Service**
   - Imagen: `luisvalle1/sigei-institutions-service:latest`
   - Puerto: 9080
   - Base de datos: MongoDB Atlas

3. **Students Service**
   - Imagen: `luisvalle1/sigei-students-service:latest`
   - Puerto: 9081
   - Base de datos: MongoDB Atlas

4. **Enrollments Service**
   - Imagen: `luisvalle1/sigei-enrollments-service:latest`
   - Puerto: 9082
   - Base de datos: PostgreSQL Neon

### Frontend
5. **Frontend Service**
   - Imagen: `luisvalle1/sigei-frontend:latest`
   - Puerto: 80
   - Tecnología: React + Vite + Nginx

## Verificación de Acceso

Para verificar que las imágenes están disponibles públicamente:

```bash
# Verificar backend services
docker pull luisvalle1/sigei-users-service:latest
docker pull luisvalle1/sigei-institutions-service:latest
docker pull luisvalle1/sigei-students-service:latest
docker pull luisvalle1/sigei-enrollments-service:latest

# Verificar frontend
docker pull luisvalle1/sigei-frontend:latest
```

## Enlaces Docker Hub

- [Users Service](https://hub.docker.com/r/luisvalle1/sigei-users-service)
- [Institutions Service](https://hub.docker.com/r/luisvalle1/sigei-institutions-service)
- [Students Service](https://hub.docker.com/r/luisvalle1/sigei-students-service)
- [Enrollments Service](https://hub.docker.com/r/luisvalle1/sigei-enrollments-service)
- [Frontend Service](https://hub.docker.com/r/luisvalle1/sigei-frontend)

## Notas Importantes

1. **Visibilidad**: Todas las imágenes deben ser públicas para que Kubernetes pueda descargarlas
2. **Tags**: Se utiliza el tag `latest` para obtener la versión más reciente
3. **Arquitectura**: Las imágenes deben ser compatibles con la arquitectura del cluster (amd64/arm64)
4. **Tamaño**: Verificar que las imágenes no sean excesivamente grandes para optimizar tiempos de descarga

## Construcción del Frontend

Si necesitas construir la imagen del frontend:

```bash
# Desde el directorio raíz del proyecto
docker build -t luisvalle1/sigei-frontend:latest .
docker push luisvalle1/sigei-frontend:latest
```