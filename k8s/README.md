# SIGEI Kubernetes Manifests

Este directorio contiene todos los manifiestos de Kubernetes necesarios para desplegar el Sistema de Gestión Educativa Integral (SIGEI).

## Arquitectura del Sistema

**Frontend:**
- React + Vite + Nginx (Puerto 80)
- Acceso externo via NodePort 30000

**Backend Microservicios:**
- users-service (Puerto 9083) - MongoDB Atlas
- institutions-service (Puerto 9080) - MongoDB Atlas  
- students-service (Puerto 9081) - MongoDB Atlas
- enrollments-service (Puerto 9082) - PostgreSQL Neon

## Estructura de Archivos

- `namespace.yml` - Namespace dedicado para SIGEI
- `secret.yml` - Secretos para credenciales de base de datos y JWT
- `service.yml` - Servicios para networking interno y externo
- `deployment.yml` - Deployments para todos los componentes

## Prerrequisitos

1. Cluster de Kubernetes funcionando
2. kubectl configurado y conectado al cluster
3. Imágenes Docker disponibles en Docker Hub:
   - `luisvalle1/sigei-users-service:latest`
   - `luisvalle1/sigei-institutions-service:latest`
   - `luisvalle1/sigei-students-service:latest`
   - `luisvalle1/sigei-enrollments-service:latest`
   - `luisvalle1/sigei-frontend:latest`

## Orden de Despliegue

1. **Namespace** - Crear el namespace sigei
2. **Secrets** - Configurar credenciales seguras
3. **Services** - Configurar networking
4. **Deployments** - Desplegar aplicaciones

## Comandos de Despliegue

### Despliegue Completo
```bash
# Aplicar todos los manifiestos en orden
kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/secret.yml
kubectl apply -f k8s/service.yml
kubectl apply -f k8s/deployment.yml

# O aplicar todo de una vez
kubectl apply -f k8s/
```

### Verificación del Despliegue
```bash
# Verificar namespace
kubectl get namespace sigei

# Verificar secrets
kubectl get secrets -n sigei

# Verificar services
kubectl get services -n sigei

# Verificar deployments
kubectl get deployments -n sigei

# Verificar pods
kubectl get pods -n sigei

# Ver logs de un pod específico
kubectl logs -n sigei deployment/users-service
```

## Acceso a la Aplicación

### Acceso Externo (NodePort)
```bash
# La aplicación estará disponible en:
http://<NODE-IP>:30000

# Para obtener la IP del nodo:
kubectl get nodes -o wide
```

### Port Forwarding para Testing Local
```bash
# Frontend
kubectl port-forward -n sigei service/frontend-service 3000:80
# Acceder en: http://localhost:3000

# Backend Services
kubectl port-forward -n sigei service/users-service 9083:9083
kubectl port-forward -n sigei service/institutions-service 9080:9080
kubectl port-forward -n sigei service/students-service 9081:9081
kubectl port-forward -n sigei service/enrollments-service 9082:9082
```

## Monitoreo y Troubleshooting

### Verificar Estado de Pods
```bash
# Ver estado detallado de pods
kubectl describe pods -n sigei

# Ver logs en tiempo real
kubectl logs -f -n sigei deployment/users-service
```

### Verificar Conectividad
```bash
# Probar conectividad entre servicios
kubectl exec -n sigei deployment/frontend -- curl http://users-service:9083/actuator/health
```

### Escalado
```bash
# Escalar un deployment
kubectl scale deployment users-service -n sigei --replicas=3

# Ver estado del escalado
kubectl get deployments -n sigei
```

## Limpieza

### Eliminar Recursos
```bash
# Eliminar todos los recursos del namespace
kubectl delete namespace sigei

# O eliminar recursos específicos
kubectl delete -f k8s/deployment.yml
kubectl delete -f k8s/service.yml
kubectl delete -f k8s/secret.yml
kubectl delete -f k8s/namespace.yml
```

## Configuración de Bases de Datos

### MongoDB Atlas
- URI: Configurada en secret `mongodb-secret`
- Base de datos: SIGEI
- Servicios: users, institutions, students

### PostgreSQL Neon
- URL: Configurada en secret `postgresql-secret`
- Servicio: enrollments

### JWT
- Secret: Configurado en secret `jwt-secret`
- Expiración: 24 horas (86400000 ms)

## Recursos Asignados

### Backend Services
- **Requests**: 200m CPU, 256Mi RAM
- **Limits**: 1000m CPU, 1Gi RAM

### Frontend
- **Requests**: 100m CPU, 128Mi RAM  
- **Limits**: 500m CPU, 512Mi RAM

## Health Checks

Todos los servicios incluyen:
- **Liveness Probe**: Verifica si el contenedor está funcionando
- **Readiness Probe**: Verifica si está listo para recibir tráfico
- **Endpoint**: `/actuator/health` (backend), `/` (frontend)