# Laboratorio de Observabilidad con Prometheus, Node Exporter y Grafana

Laboratorio básico de observabilidad y monitoreo de infraestructura desarrollado mediante Docker Compose.

El objetivo es familiarizarse con el stack Prometheus + Node Exporter + Grafana y visualizar métricas de infraestructura como CPU, memoria y almacenamiento, además de configurar reglas básicas de alerta.

---

## 📌 Objetivos

- Comprender el funcionamiento básico de Prometheus.
- Utilizar Node Exporter para exponer métricas del sistema.
- Utilizar Grafana para visualizar métricas.
- Realizar consultas mediante PromQL.
- Crear dashboards de monitoreo.
- Configurar reglas de alerta para CPU, memoria y filesystem.
- Desplegar todo el entorno mediante Docker Compose.

---

## 🏗️ Arquitectura

```text
                 Docker Desktop / WSL2
                         │
                         ▼
                ┌─────────────────┐
                │  Node Exporter  │
                │      :9100      │
                └────────┬────────┘
                         │
                      Métricas
                         │
                         ▼
                ┌─────────────────┐
                │   Prometheus    │
                │      :9090      │
                └────────┬────────┘
                         │
                       PromQL
                         │
                         ▼
                ┌─────────────────┐
                │     Grafana     │
                │      :3000      │
                └─────────────────┘

Componentes
| Componente    | Función                                  | Puerto |
| ------------- | ---------------------------------------- | -----: |
| Prometheus    | Recolección y almacenamiento de métricas |   9090 |
| Node Exporter | Exposición de métricas del sistema       |   9100 |
| Grafana       | Visualización y dashboards               |   3000 |

🛠️ Tecnologías utilizadas
Docker
Docker Compose
Prometheus
Node Exporter
Grafana
PromQL
WSL2

📂 Estructura del proyecto
Lab1_Prometheus/
│
├── docker-compose.yml
│
├── prometheus/
│   └── prometheus.yml
│
└── README.md

🚀 Despliegue
1. Clonar el repositorio
git clone <URL_DEL_REPOSITORIO>
cd Lab1_Prometheus
2. Iniciar los servicios
docker compose up -d
3. Verificar los contenedores
docker compose ps

🌐 Acceso a los servicios

Una vez iniciado el laboratorio:

Prometheus
http://localhost:9090
Grafana
http://localhost:3000
Node Exporter
http://localhost:9100/metrics

📊 Métricas monitoreadas

El laboratorio permite visualizar principalmente:

Uso de CPU.
Uso de memoria RAM.
Uso del filesystem.
Información del sistema.
Métricas históricas mediante series temporales.

⚠️ Consideración sobre Windows / WSL2

Este laboratorio fue ejecutado en Windows utilizando Docker Desktop y WSL2.

Node Exporter se ejecuta dentro del entorno Linux proporcionado por Docker/WSL2, por lo que las métricas del filesystem corresponden al entorno Linux observado por el contenedor y no representan directamente el disco físico de Windows.