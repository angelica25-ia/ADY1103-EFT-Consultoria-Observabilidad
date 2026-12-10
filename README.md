# ADY1103 – Consultoría de Monitoreo y Observabilidad
## Solución integral de observabilidad para TenPay

**Evaluación Final Transversal – ADY1103**  
**Proyecto:** Monitoreo y Observabilidad  
**Plataforma:** Amazon Web Services (AWS)  
**Herramientas:** Prometheus, Grafana, Docker, Node Exporter, Amazon CloudWatch y Amazon SNS.

---

## 1. Descripción del proyecto

El presente proyecto desarrolla e implementa una solución integral de monitoreo y observabilidad para TenPay, una empresa ficticia del sector Fintech dedicada a operaciones de trading y procesamiento de transacciones financieras.

La solución busca mejorar la continuidad operacional mediante la supervisión de infraestructura, métricas de negocio, registros de aplicación, alarmas y notificaciones.

Se implementaron herramientas de código abierto y servicios de AWS para recopilar, centralizar, analizar y visualizar información, permitiendo identificar comportamientos anómalos y evaluar el impacto operacional y económico de los incidentes.

## 2. Objetivos

### Objetivo general

Diseñar e implementar una solución de monitoreo y observabilidad que permita supervisar la infraestructura y los servicios de TenPay, detectar anomalías oportunamente y apoyar la continuidad operacional.

### Objetivos específicos

- Monitorear el uso de CPU, memoria RAM y almacenamiento.
- Supervisar las transacciones exitosas y fallidas.
- Medir la latencia de las solicitudes mediante el percentil P95.
- Identificar errores HTTP 5xx.
- Centralizar registros de aplicación mediante Amazon CloudWatch.
- Configurar alarmas y notificaciones mediante Amazon SNS.
- Construir dashboards para visualizar indicadores técnicos, de negocio y financieros.
- Incorporar criterios FinOps para clasificar recursos y evaluar costos y beneficios.

## 3. Arquitectura de la solución

La arquitectura implementada utiliza una instancia Amazon EC2 donde se despliega la aplicación TenPay y el stack de monitoreo mediante contenedores Docker.

### Componentes principales

| Componente | Función |
|---|---|
| Amazon EC2 | Infraestructura de ejecución de la solución. |
| Docker | Despliegue y administración de contenedores. |
| Aplicación TenPay | Generación de solicitudes y métricas de negocio. |
| Node Exporter | Recopilación de métricas de infraestructura. |
| Prometheus | Recolección y almacenamiento de métricas. |
| Grafana | Visualización de métricas y dashboards. |
| CloudWatch Agent | Recopilación y envío de registros. |
| CloudWatch Logs | Centralización de registros. |
| CloudWatch Logs Insights | Consulta y análisis de registros. |
| Amazon SNS | Distribución de notificaciones de alarmas. |

### Flujo de observabilidad

1. La aplicación TenPay expone métricas mediante el endpoint `/metrics`.
2. Node Exporter recopila información de infraestructura.
3. Prometheus consulta periódicamente ambas fuentes.
4. Grafana utiliza Prometheus para construir los dashboards.
5. CloudWatch Agent recopila los registros de la aplicación.
6. CloudWatch Logs centraliza los registros para su análisis.
7. Los filtros de métricas y las alarmas permiten identificar errores.
8. Amazon SNS envía notificaciones al correo electrónico suscrito.

## 4. Implementación de Prometheus

Prometheus se configuró para recopilar métricas de la aplicación TenPay y de Node Exporter.

La configuración utiliza un intervalo de recopilación de 15 segundos y un intervalo de evaluación de reglas de 15 segundos.

### Configuración de referencia: `prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - /etc/prometheus/alertas.yml

scrape_configs:
  - job_name: 'eft-api'
    metrics_path: /metrics
    static_configs:
      - targets: ['app:5000']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']
```

La aplicación expone métricas relacionadas con solicitudes HTTP, duración de peticiones y transacciones del negocio.

Node Exporter proporciona métricas del sistema operativo, incluyendo CPU, memoria RAM y almacenamiento.

## 5. Consultas PromQL

Se implementaron consultas PromQL para supervisar los principales indicadores de infraestructura y negocio.

### 5.1 Monitoreo de infraestructura

**Uso de CPU**

```promql
100 * (1 - avg by(instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```

Calcula el porcentaje de utilización del procesador a partir del tiempo en estado idle.

**Uso de memoria RAM**

```promql
100 * (1 - (
  node_memory_MemAvailable_bytes /
  node_memory_MemTotal_bytes
))
```

Calcula el porcentaje de memoria utilizada respecto de la memoria total.

**Uso de almacenamiento**

```promql
100 * (1 -
  node_filesystem_avail_bytes{
    mountpoint="/",
    fstype!="tmpfs"
  } /
  node_filesystem_size_bytes{
    mountpoint="/",
    fstype!="tmpfs"
  }
)
```

Permite identificar el porcentaje de ocupación del sistema de archivos raíz.

Se definieron umbrales de alerta de infraestructura superiores al 85 % durante cinco minutos.

### 5.2 Monitoreo de negocio

**Transacciones exitosas y fallidas**

```promql
sum by (state) (rate(business_transactions_total[1m]))
```

Permite visualizar la tasa de operaciones según su estado.

**Latencia P95**

```promql
histogram_quantile(
  0.95,
  sum by (le, endpoint)(
    rate(http_request_duration_seconds_bucket[1m])
  )
)
```

Calcula el percentil 95 de latencia por endpoint.

**Porcentaje de errores HTTP 5xx**

```promql
100 * sum(rate(http_requests_total{status_code=~"5.."}[1m]))
/
sum(rate(http_requests_total[1m]))
```

Calcula el porcentaje de respuestas HTTP 5xx respecto del total de solicitudes.

## 6. Dashboards en Grafana

Se implementaron tres dashboards para supervisar distintos aspectos de la operación.

### Dashboard 01 – Monitoreo de Infraestructura EC2

Indicadores:
- Uso de CPU.
- Uso de memoria RAM.
- Uso de almacenamiento.
- Detección de condiciones de sobrecarga.
- Umbrales de advertencia y criticidad.

### Dashboard 02 – Monitoreo de Negocio TenPay

Indicadores:
- Transacciones exitosas y fallidas.
- Latencia P95 por endpoint.
- Porcentaje de errores HTTP 5xx.

### Dashboard 03 – Monitoreo de Costos y Pérdidas TenPay

Indicadores:
- Pérdida económica estimada del incidente.
- Estimación horaria por servicio y ambiente.
- Evolución del costo estimado por servicio.

La pérdida de USD 43.050 corresponde al impacto económico documentado en el post-mortem. Las series de costos utilizadas en los gráficos son datos referenciales y no representan una factura real de AWS.

## 7. Centralización de logs con Amazon CloudWatch

Se configuró CloudWatch Agent para recopilar registros de la aplicación TenPay y enviarlos al siguiente grupo de logs:

`/aws/ec2/tenpay/transactions`

Se desarrollaron consultas mediante CloudWatch Logs Insights para:

- Identificar solicitudes con errores HTTP 500 y 503.
- Analizar la cantidad de eventos registrados por minuto.
- Revisar la actividad HTTP de la aplicación.

La centralización permite complementar las métricas de Prometheus con información detallada de los eventos registrados.

## 8. Alarmas y notificaciones

Se implementó un mecanismo de monitoreo activo mediante Amazon CloudWatch.

### Configuración

- **Filtro de métricas:** `TenPay_HTTP_Errors`
- **Namespace:** `EFT/TenPay`
- **Alarma:** `ALARM_TenPay_HTTP_Errors`
- **Estadística:** Sum
- **Período:** 1 minuto
- **Umbral:** mayor o igual a 1 evento.
- **Notificaciones:** Amazon SNS.
- **Tema SNS:** `TenPay_Alerts`

Se confirmó la suscripción de correo electrónico y se verificó la activación de la alarma y la recepción de una notificación durante las pruebas.

## 9. Simulación del incidente y recuperación

Se ejecutó una simulación controlada mediante el mecanismo disponible en la aplicación TenPay.

Activación:

```bash
curl -X POST http://localhost:5000/simulate_downtime
```

La aplicación confirmó el estado:

`ACTIVO (SEV-1 SIMULATED)`

Durante el incidente se observaron los siguientes comportamientos:

- Incremento de errores HTTP 5xx, llegando al 100 % en la visualización.
- Aumento de la latencia P95, aproximadamente hasta 9,7 segundos.
- Caída de las transacciones exitosas a cero.
- Continuidad de las métricas de infraestructura, sin saturación crítica de CPU, RAM o disco.

La prueba permitió observar que un servicio puede presentar una degradación grave desde la perspectiva del negocio sin que necesariamente exista saturación de recursos de infraestructura.

### Recuperación

Para desactivar la simulación se ejecutó nuevamente:

```bash
curl -X POST http://localhost:5000/simulate_downtime
```

La aplicación confirmó:

`INACTIVO (RECUPERADO)`

Posteriormente se observó la recuperación de las transacciones exitosas, la disminución de la latencia y la reducción de errores HTTP 5xx.

**Nota:** la simulación reproduce anomalías controladas en el comportamiento de la aplicación. No representa una prueba de saturación real de CPU o de infraestructura.

## 10. FinOps y análisis costo-beneficio

El post-mortem de TenPay establece una pérdida estimada de USD 1.050 por minuto durante un incidente de 41 minutos.

**Cálculo:**

`41 minutos × USD 1.050/minuto = USD 43.050`

Se desarrollaron tres escenarios hipotéticos de reducción de pérdidas:

| **Reducción del impacto** | **Beneficio estimado** |
| ------------------------- | ---------------------- |
| 25 %                      | USD 10.762,50          |
| 50 %                      | USD 21.525             |
| 75 %                      | USD 32.287,50          |

Estos escenarios representan proyecciones y no resultados medidos durante el laboratorio.

Desde la perspectiva FinOps, se incorporó una visualización de costos estimados de infraestructura para apoyar el análisis del consumo de recursos en AWS. Estos valores son referenciales y no corresponden a una factura real del servicio.

Los valores de costos visualizados en Grafana deben diferenciarse de los cargos reales de AWS. Para determinar el costo total de la solución sería necesario considerar el consumo efectivo de EC2, EBS, CloudWatch, transferencia de datos y demás servicios utilizados.

## 11. Taxonomía de etiquetas FinOps

Se definió una clasificación común para los recursos utilizados en el proyecto.

| Etiqueta | Valor | Propósito |
|---|---|---|
| Project | TenPay | Identificación del proyecto. |
| Owner | ADY1103 | Identificación del responsable. |
| CostCenter | FinOps | Clasificación del centro de costos. |
| Environment | Lab | Identificación del ambiente. |
| Service | Observability | Identificación del servicio. |

Se aplicaron etiquetas a recursos como la instancia EC2, el grupo de logs de CloudWatch y el tema SNS.

## 12. Evidencias del proyecto

Las evidencias permiten verificar la implementación de la solución de observabilidad y el comportamiento de los servicios TenPay durante los escenarios de operación normal, incidente y recuperación.

### 12.1 Evidencias de dashboards

Se documentaron los tres dashboards implementados en Grafana para cada escenario de prueba.

**Estado normal**
- [Dashboard 01 – Infraestructura](Evidencias/estado_normal/dashboard_1_Activo.png)
- [Dashboard 02 – Negocio](Evidencias/estado_normal/dashboard_2_Activo.png)
- [Dashboard 03 – Costos y Pérdidas](Evidencias/estado_normal/dashboard_3_Activo.png)

**Incidente SEV-1 simulado**
- [Dashboard 01 – Infraestructura](Evidencias/Incidente/dashboard_1_Incidente.png)
- [Dashboard 02 – Negocio](Evidencias/Incidente/dashboard_2_Incidente.png)
- [Dashboard 03 – Costos y Pérdidas](Evidencias/Incidente/dashboard_3_Incidente.png)

**Recuperación del servicio**
- [Dashboard 01 – Infraestructura](Evidencias/recuperacion/dashboard_1_Recuperado.png)
- [Dashboard 02 – Negocio](Evidencias/recuperacion/dashboard_2_Recuperado.png)
- [Dashboard 03 – Costos y Pérdidas](Evidencias/recuperacion/dashboard_3_Recuperado.png)

### 12.2 Evidencias de Amazon CloudWatch y SNS

Se incorporaron capturas que demuestran la centralización y análisis de registros, la detección de errores HTTP y la activación de notificaciones automáticas.

- [Actividad HTTP](Evidencias/cloudwatch/Evidencia_03_Actividad_HTTP.png)
- [Consulta y análisis de logs](Evidencias/cloudwatch/Evidencia_CloudWatch_Logs_TenPay.png)
- [Alarma CloudWatch](Evidencias/cloudwatch/Alarma_CloudWatch_SNS_TenPay.png)
- [Notificación automática SNS](Evidencias/cloudwatch/SNS.png)

### 12.3 Video demostrativo

Se incluye un video de la ejecución de los dashboards, mostrando su comportamiento durante los escenarios de operación normal, incidente simulado y recuperación.

- [Ver video demostrativo de los dashboards](Evidencias/Video/screen-capture%20(8).mp4)

Estas evidencias respaldan visualmente el funcionamiento de la arquitectura implementada y permiten observar la respuesta de las herramientas de monitoreo ante el incidente simulado.

## 13. Conclusiones

La implementación permitió desarrollar una solución integral de monitoreo y observabilidad para TenPay, integrando métricas de infraestructura, indicadores de negocio, centralización de registros, alarmas y notificaciones.

Prometheus y Grafana proporcionaron visibilidad sobre el comportamiento de la aplicación y sus recursos tecnológicos. Amazon CloudWatch permitió centralizar los registros y generar alarmas integradas con SNS.

La simulación permitió verificar la detección de anomalías en el comportamiento transaccional y observar la recuperación del servicio.

Finalmente, el análisis FinOps permitió dimensionar el impacto económico potencial de las interrupciones y establecer criterios para la clasificación y seguimiento de los recursos.

La observabilidad constituye una capacidad fundamental para mejorar la detección temprana de incidentes, apoyar la continuidad operacional y reducir el impacto económico de las interrupciones.

## 14. Declaración de uso de Inteligencia Artificial

Se utilizó ChatGPT (OpenAI) como herramienta de apoyo durante el desarrollo del proyecto, principalmente para actividades de análisis, documentación, comprensión de conceptos de monitoreo y observabilidad, resolución de problemas técnicos y revisión de la redacción.

La herramienta se utilizó como apoyo al trabajo realizado, mientras que la implementación, ejecución de configuraciones, pruebas y validación de evidencias fueron desarrolladas por la estudiante.

**Prompts utilizados:**

- Explica cómo configurar Prometheus para recopilar métricas de una aplicación y de la infraestructura mediante Node Exporter.
- Revisa la configuración de Prometheus y Docker Compose, identificando posibles errores y oportunidades de mejora.
- Explica cómo interpretar métricas de CPU, memoria, disco, latencia P95 y errores HTTP en Grafana.
- Revisa la documentación técnica del proyecto y mejora su claridad, coherencia y presentación.

---

**Proyecto académico – ADY1103 Monitoreo y Observabilidad**  
**Caso de estudio: TenPay**
