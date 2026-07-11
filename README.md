# DevOps Backend Ventas - Innovatech Chile

## Descripción

Este repositorio contiene el microservicio Backend de Ventas del proyecto Innovatech Chile.

El servicio fue desarrollado con Spring Boot y Java 17. Se encuentra contenedorizado mediante Docker y se despliega en una instancia EC2 privada de AWS. Además, utiliza una base de datos MySQL ejecutada en contenedor, con persistencia mediante volúmenes Docker.

## Tecnologías utilizadas

- Java 17
- Spring Boot
- Maven
- Spring Data JPA
- MySQL
- Docker
- Docker Compose
- GitHub Actions
- Docker Hub
- AWS EC2

## Arquitectura del servicio (actualizada — EFT, migración de EC2 a EKS)

A partir de la EFT el proyecto se orquesta con **Amazon EKS** en lugar de
instancias EC2 sueltas. El microservicio de ventas corre en pods dentro de
un Deployment, con su propia base de datos MySQL como StatefulSet dentro
del mismo namespace `innovatech`.

```text
Internet
   |
   v
Network Load Balancer (Service type=LoadBalancer)
   |
   v
Deployment back-ventas (2-6 réplicas, HPA por CPU/memoria)
   |
   v
Service ClusterIP mysql-ventas -> StatefulSet mysql-ventas (emptyDir efimero)
```

Los nodos del cluster (t3.small, min 2 / max 4) viven en subredes privadas
de la VPC; solo el Network Load Balancer queda expuesto a Internet. Todo el
detalle de la definición del cluster está en `infra/README.md`
(carpeta compartida del proyecto) y los manifiestos de este servicio en
`k8s/`.

### Configuración del cluster y autoscaling (HPA)

- **Nodos**: 2 nodos t3.small como línea base, Auto Scaling Group con
  capacidad de crecer a 4 si el cluster se queda sin CPU/memoria disponible
  para programar más pods.
- **Autoscaling de la app**: `HorizontalPodAutoscaler` (`k8s/20-back-ventas.yaml`)
  con mínimo 2 y máximo 6 réplicas, target 60% CPU y 75% memoria. Se eligió
  HPA (a nivel de pod) en vez de solo depender del Cluster Autoscaler porque
  reacciona en segundos ante picos de tráfico, mientras que escalar nodos
  toma minutos; el HPA cubre el caso común y el Cluster Autoscaler solo
  entra si ya no caben más pods en los nodos actuales.
- **Balanceo de carga**: el Service `back-ventas` es tipo `LoadBalancer`
  (anotado para provisionar un NLB de AWS), que reparte el tráfico entre
  todas las réplicas activas del Deployment usando round-robin a nivel de
  conexión.
- **Logs y métricas**: logs de aplicación vía `kubectl logs` o CloudWatch Logs
  (cluster logging del control plane habilitado vía `aws eks update-cluster-config`);
  métricas de CPU/memoria vía `kubectl top pods -n innovatech` (metrics-server) —
  es la misma fuente de datos que usa el HPA para decidir si escala. Se intento
  ademas habilitar CloudWatch Container Insights para metricas de contenedores,
  pero quedo bloqueado por una restriccion de IAM/SCP propia del AWS Academy
  Learner Lab (detalle en la seccion 8.4 del informe).
