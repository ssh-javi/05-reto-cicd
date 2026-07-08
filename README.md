# 🎯 Proyecto Día 5: Continuous Deployment con Feedback Loop (SRE + DevSecOps)

Este proyecto representa el punto medio del reto de **10 días de CI/CD y GitOps**, incorporando un componente fundamental de cualquier plataforma moderna: **la observabilidad**.

Hasta este punto, el pipeline era capaz de construir, analizar, publicar y desplegar aplicaciones de forma automatizada. En este quinto día, el flujo evoluciona hacia un modelo más maduro donde la plataforma no solo despliega software, sino que también **observa su comportamiento en producción y genera un lazo continuo de retroalimentación (Feedback Loop)**.

La arquitectura combina prácticas de **DevSecOps**, **GitOps** y **Site Reliability Engineering (SRE)** utilizando Kubernetes, Prometheus y mecanismos de descubrimiento dinámico basados en RBAC.

---

# 🏗️ Arquitectura del Repositorio (Umbrella Setup)

Este repositorio funciona como un **Umbrella Repository**, centralizando la gestión de múltiples repositorios mediante **Git Submodules**.

Cada submódulo mantiene una responsabilidad claramente definida:

- **05-app-repo** → Desarrollo, CI y seguridad.
- **05-infra-repo** → GitOps, despliegues y observabilidad.

```text
05-sre-observability/
├── 05-app-repo/      # Git Submodule: Go API + GitHub Actions (CI)
└── 05-infra-repo/    # Git Submodule: Kustomize + Prometheus (CD)
```

## Responsabilidades

| Repositorio | Propósito |
|------------|------------|
| 05-app-repo | Código fuente de la API en Go, Dockerfile, GitHub Actions y controles DevSecOps |
| 05-infra-repo | Manifiestos Kubernetes, Kustomize, ArgoCD y stack de observabilidad |
| 05-sre-observability | Punto único de acceso para todo el laboratorio |

---

# 🔄 Flujo de Extremo a Extremo (End-to-End)

## 1️⃣ CI & Security (App Repo)

Un cambio en la aplicación inicia automáticamente el pipeline de integración continua.

```text
Developer
   │
   ▼
GitHub Actions
   │
   ├── Trivy Filesystem Scan
   ├── Docker Buildx
   ├── Trivy Image Scan
   │
   ▼
Docker Hub
```

### Pipeline

1. Commit o Pull Request sobre la aplicación Go.
2. GitHub Actions ejecuta validaciones automáticas.
3. Trivy analiza vulnerabilidades del código y dependencias.
4. Docker Buildx construye la imagen.
5. Trivy realiza un escaneo sobre la imagen generada.
6. La imagen es publicada en Docker Hub.
7. Un paso automatizado con `yq` actualiza el tag dentro del repositorio GitOps.

---

## 2️⃣ CD & GitOps (Infra Repo)

Una vez actualizado el manifiesto GitOps:

```text
GitHub Infra Repo
         │
         ▼
      ArgoCD
         │
         ▼
   Kubernetes
```

### Flujo

1. Se actualiza el tag de imagen.
2. ArgoCD detecta el cambio.
3. Sincroniza el estado deseado.
4. Aplica los recursos mediante Kustomize.
5. Kubernetes actualiza la aplicación en el namespace:

```yaml
namespace: argo-prod
```

---

## 3️⃣ Observabilidad Nativa (SRE)

La aplicación expone métricas compatibles con Prometheus.

```text
Go API
  │
  ▼
/metrics
  │
  ▼
Prometheus
```

### Características

- Instrumentación con la librería oficial de Prometheus.
- Descubrimiento automático de Pods.
- Recolección de métricas basada en anotaciones.
- Permisos gestionados mediante RBAC.
- Monitoreo continuo de la aplicación desplegada.

Prometheus es desplegado utilizando el mismo flujo GitOps que el resto de la plataforma.

---

# 🛠️ Stack Tecnológico

| Componente | Tecnología |
|------------|------------|
| Lenguaje | Go 1.26 |
| Contenedores | Docker |
| Registry | Docker Hub |
| CI | GitHub Actions |
| Seguridad | Trivy |
| GitOps | ArgoCD |
| Orquestación | Kubernetes (Minikube) |
| Configuración | Kustomize |
| Observabilidad | Prometheus |
| Manipulación YAML | yq |
| Control de Versiones | Git |

---

# 📊 Verificación de Métricas (Evidencia SRE)

## Generar tráfico hacia la aplicación

Exponer localmente el servicio:

```bash
kubectl port-forward svc/go-api-service \
8080:8080 \
-n argo-prod
```

Generar solicitudes:

```bash
curl http://localhost:8080
curl http://localhost:8080
curl http://localhost:8080
```

---

## Validar endpoint de métricas

```bash
curl http://localhost:8080/metrics
```

Ejemplo de salida:

```text
go_api_http_requests_total{path="/",status="200"} 3
```

---

## Acceder a Prometheus

Exponer Prometheus localmente:

```bash
kubectl port-forward svc/prometheus-service \
9090:9090 \
-n argo-prod
```

Acceder desde el navegador:

```text
http://localhost:9090
```

Consultar:

```promql
go_api_http_requests_total
```

o

```promql
rate(go_api_http_requests_total[1m])
```

---

# 🧠 Lecciones Aprendidas (Seniority Highlights)

> En entornos reales, los desafíos más importantes rara vez están en escribir código. Generalmente aparecen en la integración entre herramientas, control de versiones y operación de plataformas distribuidas.

### 🔹 Compatibilidad del Toolchain

Se detectaron inconsistencias entre el compilador local y el entorno de construcción dentro del contenedor.

**Solución:**
- Migración completa del proyecto a Go 1.26.
- Alineación de versiones entre desarrollo local y Docker Builder.

---

### 🔹 Conflictos Git en Automatizaciones

El pipeline actualizaba automáticamente manifiestos GitOps mientras el desarrollador realizaba cambios manuales.

**Problema observado:**

```text
non-fast-forward
```

**Solución:**

- Estrategia de sincronización previa.
- Pull antes del commit automatizado.
- Gestión correcta de conflictos desde CI/CD.

---

### 🔹 Restricciones de Seguridad de Kustomize

Kustomize bloquea referencias fuera del directorio raíz.

Ejemplo:

```text
../
```

Esto generó errores al intentar reutilizar configuraciones compartidas.

**Solución:**

Diseño de un **Kustomization centralizador**, donde todas las aplicaciones son referenciadas desde un único punto de entrada GitOps.

---

### 🔹 Descubrimiento de Servicios para Prometheus

Inicialmente Prometheus no tenía visibilidad sobre otros recursos del clúster.

**Solución:**

Implementación de:

```yaml
ClusterRole
ClusterRoleBinding
```

para habilitar:

- Descubrimiento de Pods.
- Descubrimiento de Services.
- Lectura de Endpoints.
- Scraping automático de métricas.

---

# 🚀 Resultado Final

Al finalizar este laboratorio se obtiene una plataforma capaz de:

✅ Analizar vulnerabilidades antes del despliegue.

✅ Construir y publicar imágenes automáticamente.

✅ Actualizar infraestructura mediante GitOps.

✅ Sincronizar cambios con ArgoCD.

✅ Desplegar aplicaciones en Kubernetes.

✅ Exponer métricas de aplicación.

✅ Recolectar telemetría con Prometheus.

✅ Implementar un verdadero **Feedback Loop de SRE**, donde producción genera información que vuelve al ciclo de mejora continua.

---

**Día 5/10 — DevSecOps + Observability + GitOps**

`Code → Scan → Build → Deploy → Observe → Improve`
