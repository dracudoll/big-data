# Big Data

Portafolio de ingeniería de datos desarrollado en la asignatura Big Data de Ingeniería en Informática (Duoc UC, 2026). Incluye el diseño de una arquitectura híbrida para la gestión del riesgo de incendios forestales y laboratorios de procesamiento batch y streaming en Google Cloud Platform (GCP).

## Plataforma de Big Data para la resiliencia de infraestructura crítica de salud

El caso de estudio propone integrar información histórica de incendios forestales, datos meteorológicos y ubicación de establecimientos de salud en Chile para apoyar el análisis territorial y la generación de alertas tempranas.

### Arquitectura y gobierno de datos

La solución conceptual utiliza una arquitectura Lambda para combinar una capa batch de datos históricos con una capa de procesamiento en tiempo real. Considera registros de incendios de 2002 a 2020, fuentes geoespaciales y actualizaciones meteorológicas cada cinco minutos como requerimientos del diseño.

- Ingesta de eventos: Apache Kafka.
- Procesamiento distribuido: Apache Spark.
- Almacenamiento: Data Lake (AWS S3 como alternativa propuesta).
- Visualización: Power BI / Tableau.
- Gobierno de datos: validación de calidad, catálogo de metadatos, roles, linaje, auditoría y políticas de retención.

Estas tecnologías corresponden a la arquitectura propuesta; los laboratorios prácticos utilizan servicios de GCP.

Documentación: [Informe de arquitectura](health-infrastructure-resilience/documentation/BigData_EA1.pdf) · [Presentación inicial](health-infrastructure-resilience/documentation/BigData_EA1_Presentacion.pptx)

### Procesamiento batch — Rainier Climbs

Laboratorio guiado GSP823 de Google Cloud Platform, utilizando registros de escalada y observaciones meteorológicas del Monte Rainier como caso práctico de ETL.

```mermaid
flowchart LR
    A[Datos Rainier Climbs] --> B[Cloud Storage]
    B --> C[Dataprep]
    C --> D[BigQuery]
```

El informe documenta la ingesta de archivos en Cloud Storage, el muestreo aleatorio sobre 21.007 filas, la estandarización de fechas y tipos de datos, los cruces de fuentes y el tratamiento de valores faltantes mediante COALESCE, con exportación de resultados a BigQuery.

- [Flujo original de Dataprep (JSON5)](health-infrastructure-resilience/batch-processing/flow_Rainier_Climbs.json5)
- [Informe técnico](health-infrastructure-resilience/batch-processing/BigData_EA2.docx)
- [Presentación del laboratorio](health-infrastructure-resilience/batch-processing/BigData_EA2_Presentacion.pdf)

### Procesamiento streaming — GCP

El tercer informe documenta un flujo de ingesta y procesamiento continuo de eventos JSON mediante servicios gestionados y una arquitectura desacoplada basada en eventos.

```mermaid
flowchart LR
    A[HTTP POST / Make Webhook] --> B[Cloud Run]
    B --> C[Pub/Sub]
    C --> D[Dataflow]
    D --> E[BigQuery]
    E --> F[Looker Studio]
```

Se describe un microservicio Python 3.10 para publicar mensajes en Pub/Sub, un job de Dataflow para transferir registros a BigQuery, el uso de Cloud Storage como zona temporal y criterios de deduplicación basados en marcas temporales y claves de negocio. El informe también documenta la etapa de visualización en Looker Studio.

- [Informe técnico de streaming](health-infrastructure-resilience/streaming/BigData_EA3.docx)
- [Presentación final del proyecto](health-infrastructure-resilience/documentation/BigData_ET_Presentacion.pptx)

## Tecnologías y competencias

| Área | Tecnologías y conceptos |
| --- | --- |
| Ingeniería de datos | ETL, ingesta batch y streaming, calidad y transformación de datos |
| Cloud | Google Cloud Platform, Cloud Storage, BigQuery, Cloud Run, Pub/Sub, Dataflow |
| Transformación | Dataprep, recetas de transformación, JSON5, casting, COALESCE |
| Integración | Make, webhooks, HTTP POST, JSON, servicios serverless |
| Visualización | Looker Studio; Power BI y Tableau en la propuesta |
| Arquitectura | Lambda, arquitectura basada en eventos, Data Lake, Apache Kafka y Spark como tecnologías propuestas |
| Gobierno de datos | Metadatos, linaje, control de acceso, auditoría y ciclo de vida |

## Estructura del repositorio

```text
big-data/
├── health-infrastructure-resilience/
│   ├── batch-processing/
│   │   ├── flow_Rainier_Climbs.json5
│   │   ├── BigData_EA2.docx
│   │   └── BigData_EA2_Presentacion.pdf
│   ├── streaming/
│   │   └── BigData_EA3.docx
│   └── documentation/
│       ├── BigData_EA1.pdf
│       ├── BigData_EA1_Presentacion.pptx
│       └── BigData_ET_Presentacion.pptx
└── README.md
```

## Reproducibilidad y alcance

- El flujo JSON5 se conserva tal como fue exportado de Dataprep. Para reutilizarlo se requieren un entorno compatible, los datasets del laboratorio y la adaptación de las referencias a recursos temporales de Qwiklabs. No es un script de ejecución independiente.
- El flujo streaming se conserva como documentación y evidencias del laboratorio. No se dispone aquí del código fuente independiente del microservicio, de las configuraciones completas de despliegue ni de un dashboard exportado.
- La arquitectura de alerta temprana para incendios forestales es una propuesta académica. Los laboratorios demuestran componentes de ingeniería de datos, pero no constituyen evidencia de un sistema nacional de alertas operando en producción ni de una integración completa de las fuentes reales de incendios y salud.
- No se han vuelto a ejecutar los pipelines ni se han verificado métricas de latencia, disponibilidad o rendimiento fuera del entorno académico original.

Trabajo académico colaborativo. Los informes, presentaciones y flujo de transformación corresponden a los entregables originales del proyecto, organizados para su consulta en este portafolio.
