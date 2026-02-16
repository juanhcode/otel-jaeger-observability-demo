# OpenTelemetry + Jaeger Demo

Proyecto demostrativo para instrumentar una aplicación Spring Boot
usando OpenTelemetry Java Agent.

------------------------------------------------------------------------

# 📦 Stack

-   Spring Boot
-   H2 Database
-   OpenTelemetry Java Agent
-   OpenTelemetry Collector
-   Jaeger
-   Docker Compose

------------------------------------------------------------------------

# 🚀 Ejecución

## 1️⃣ Levantar infraestructura

docker compose up -d

Jaeger UI:

http://localhost:16686

------------------------------------------------------------------------

## 2️⃣ Compilar

mvn clean package

------------------------------------------------------------------------

## 📥 Descargar OpenTelemetry Java Agent

Repositorio oficial:

https://github.com/open-telemetry/opentelemetry-java-instrumentation

Pasos:

1.  Ir a la sección **Releases**

2.  Descargar el archivo:

    opentelemetry-javaagent.jar

También puedes ir directamente a:

https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases

Coloca el archivo en la raíz del proyecto.

------------------------------------------------------------------------

## 3️⃣ Variables

export OTEL_PROTOCOL="grpc" export
OTEL_EXPORTER_OTLP_ENDPOINT="http://127.0.0.1:4318" export
OTEL_METRICS_EXPORTER=none

------------------------------------------------------------------------

## 4️⃣ Ejecutar

java -javaagent:opentelemetry-javaagent.jar -jar demo-0.0.1-SNAPSHOT.jar

------------------------------------------------------------------------

# 🧪 Endpoints

POST /user GET /user

------------------------------------------------------------------------

# 👀 Visualización

Abrir:

http://localhost:16686

Seleccionar servicio: my-service

------------------------------------------------------------------------

# 📚 Conceptos

-   Trace
-   Span
-   OTLP
-   Collector
-   Exporter

------------------------------------------------------------------------

# ✍ Autor

Juan Manuel Hoyos
