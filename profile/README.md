# SWIM Developer

**Open-source reference implementation of [SWIM](https://www.eurocontrol.int/concept/system-wide-information-management) (System Wide Information Management) services for aviation, built on Red Hat OpenShift.**

SWIM is a global ICAO mandate (EU Regulation 2021/116, CP1) requiring Air Navigation Service Providers to adopt standardized, service-oriented data exchange. This project provides production-ready components so that ANSPs, AISPs, integrators, and developers can deploy compliant SWIM services without vendor lock-in.

> *Open standards deserve open implementations.*

Visit **[swim-developer.github.io](https://swim-developer.github.io)** for full documentation, architecture details, and getting started guides.

---

## Repository Map

The repositories are organized in layers. **Build order matters**: each layer depends on the ones above it.

### 1. Parent POM

| Repository | Description |
|---|---|
| [swim-developer-root](https://github.com/swim-developer/swim-developer-root) | Root POM, parent for all Maven modules. Clone and install first. |

### 2. Data Models

JAXB bindings for aviation XML standards. Required by all services.

| Repository | Standard |
|---|---|
| [swim-aixm-model](https://github.com/swim-developer/swim-aixm-model) | AIXM 5.1.1 + GML 3.2.1 (aeronautical information) |
| [swim-fixm-model-ed254](https://github.com/swim-developer/swim-fixm-model-ed254) | FIXM 4.3 / ED-254 (arrival sequence) |
| [swim-fixm-ffice-model](https://github.com/swim-developer/swim-fixm-ffice-model) | FIXM 4.3 / FF-ICE (flight filing) |

### 3. Framework

Reusable infrastructure extracted from production services. Implements Hexagonal Architecture with SPI-based extension points.

| Repository | Description |
|---|---|
| [swim-developer-framework](https://github.com/swim-developer/swim-developer-framework) | Core framework: 3 modules (core + consumer + provider). AMQP, Kafka, health, security, inbox/outbox patterns. |
| [swim-developer-extensions](https://github.com/swim-developer/swim-developer-extensions) | Extension point implementations: Kafka inbox store, inbox reader, outbox routers. |
| [swim-developer-validators](https://github.com/swim-developer/swim-developer-validators) | Shared validator base libraries (consumer + provider). |
| [swim-developer-add-ons](https://github.com/swim-developer/swim-developer-add-ons) | Artemis ACK audit plugin, Keycloak SWIM role SPI. |

### 4. SWIM Services

Each SWIM service is a Provider/Consumer pair. Provider publishes data to external consumers. Consumer receives data from external providers. They are **independent products** targeting different customers.

#### Digital NOTAM (AIXM 5.1.1)

| Repository | Role | Database |
|---|---|---|
| [swim-digital-notam-provider](https://github.com/swim-developer/swim-digital-notam-provider) | AISP (publishes NOTAMs) | PostgreSQL |
| [swim-digital-notam-consumer](https://github.com/swim-developer/swim-digital-notam-consumer) | ANSP (receives NOTAMs) | MongoDB |

#### ED-254 Arrival Sequence (FIXM 4.3)

| Repository | Role | Database |
|---|---|---|
| [swim-ed254-provider](https://github.com/swim-developer/swim-ed254-provider) | ATSU (publishes arrival sequences) | PostgreSQL |
| [swim-ed254-consumer](https://github.com/swim-developer/swim-ed254-consumer) | ANSP (receives arrival sequences) | MongoDB |

#### FF-ICE Flight Filing (FIXM 4.3)

| Repository | Role | Database |
|---|---|---|
| [swim-ffice-provider](https://github.com/swim-developer/swim-ffice-provider) | eASP (publishes flight plans) | PostgreSQL |
| [swim-ffice-consumer](https://github.com/swim-developer/swim-ffice-consumer) | ANSP (receives flight plans) | MongoDB |

### 5. Conformance Validators

Test counterparts for each service. Consumer validators simulate external providers. Provider validators run conformance scenarios against live providers.

| Repository | Tests against |
|---|---|
| [swim-dnotam-consumer-validator](https://github.com/swim-developer/swim-dnotam-consumer-validator) | DNOTAM Consumer (mock AISP) |
| [swim-dnotam-provider-validator](https://github.com/swim-developer/swim-dnotam-provider-validator) | DNOTAM Provider (conformance client) |
| [swim-ed254-consumer-validator](https://github.com/swim-developer/swim-ed254-consumer-validator) | ED-254 Consumer (mock ATSU) |
| [swim-ed254-provider-validator](https://github.com/swim-developer/swim-ed254-provider-validator) | ED-254 Provider (conformance client) |
| [swim-ffice-consumer-validator](https://github.com/swim-developer/swim-ffice-consumer-validator) | FF-ICE Consumer (mock eASP) |
| [swim-ffice-provider-validator](https://github.com/swim-developer/swim-ffice-provider-validator) | FF-ICE Provider (conformance client) |

### 6. Maven Archetypes

Scaffold new SWIM services in minutes.

| Repository | Generates |
|---|---|
| [swim-provider-archetype](https://github.com/swim-developer/swim-provider-archetype) | New SWIM provider project |
| [swim-consumer-archetype](https://github.com/swim-developer/swim-consumer-archetype) | New SWIM consumer project |
| [swim-model-archetype](https://github.com/swim-developer/swim-model-archetype) | New JAXB data model project |

### 7. Deployment and Operations

| Repository | Description |
|---|---|
| [swim-operator](https://github.com/swim-developer/swim-operator) | Kubernetes Operator (Go). Automates provisioning of all SWIM components on OpenShift. |
| [swim-deploy-minikube](https://github.com/swim-developer/swim-deploy-minikube) | Deployment scripts for Minikube (local Kubernetes). |
| [swim-deploy-openshift-local](https://github.com/swim-developer/swim-deploy-openshift-local) | Deployment scripts for OpenShift Local (CRC). |

### 8. Examples and Portal

| Repository | Description |
|---|---|
| [swim-example-apps](https://github.com/swim-developer/swim-example-apps) | Demo applications: DNOTAM Event Publisher, Operations Dashboard, ED-254 Arrival Flow Manager (Quarkus + React + PatternFly). |
| [swim-developer.github.io](https://github.com/swim-developer/swim-developer.github.io) | Project website and documentation portal. |

---

## Technology Stack

| Layer | Technology |
|---|---|
| Platform | Red Hat OpenShift (Kubernetes) |
| Runtime | Quarkus, Java 21 |
| Messaging | ActiveMQ Artemis (AMQP 1.0), Apache Kafka (Strimzi) |
| Databases | PostgreSQL (providers), MongoDB (consumers) |
| Security | mTLS (X.509), JWT/OIDC (Keycloak) |
| Observability | OpenTelemetry, Prometheus, Grafana, Loki, Tempo |
| Operator | Go, Operator SDK, OLM |

## Compliance

| Standard | Scope |
|---|---|
| [EUROCONTROL SPEC-170](https://www.eurocontrol.int/publication/spec-170-swim-ti-yellow-profile) | SWIM-TI Yellow Profile (protocols, security, TLS 1.3) |
| [EUROCAE ED-254](https://www.eurocae.net/) | Arrival Sequence Service (Extended AMAN) |
| [EU Regulation 2021/116](https://eur-lex.europa.eu/eli/reg_impl/2021/116/oj) | Common Project One (CP1) |
| AIXM 5.1.1 | Aeronautical Information Exchange Model |
| FIXM 4.3 | Flight Information Exchange Model |
| AMQP 1.0 | Messaging protocol (over TLS 1.3, per SWIM-TIYP-0008) |

## Quick Start

Clone and install the shared dependencies in this order (requires JDK 21+ and Maven 3.9+):

**Linux / macOS:**

```bash
# 1. Parent POM
git clone https://github.com/swim-developer/swim-developer-root.git
cd swim-developer-root && ./mvnw clean install -DskipTests && cd ..

# 2. Data Models
git clone https://github.com/swim-developer/swim-aixm-model.git
cd swim-aixm-model && ./mvnw clean install -DskipTests && cd ..

git clone https://github.com/swim-developer/swim-fixm-model-ed254.git
cd swim-fixm-model-ed254 && ./mvnw clean install -DskipTests && cd ..

git clone https://github.com/swim-developer/swim-fixm-ffice-model.git
cd swim-fixm-ffice-model && ./mvnw clean install -DskipTests && cd ..

# 3. Framework
git clone https://github.com/swim-developer/swim-developer-framework.git
cd swim-developer-framework && ./mvnw clean install -DskipTests && cd ..

# 4. Extensions
git clone https://github.com/swim-developer/swim-developer-extensions.git
cd swim-developer-extensions && ./mvnw clean install -DskipTests && cd ..

# 5. Validators
git clone https://github.com/swim-developer/swim-developer-validators.git
cd swim-developer-validators && ./mvnw clean install -DskipTests && cd ..
```

**Windows (CMD or PowerShell):**

```cmd
rem 1. Parent POM
git clone https://github.com/swim-developer/swim-developer-root.git
cd swim-developer-root && mvnw.cmd clean install -DskipTests && cd ..

rem 2. Data Models
git clone https://github.com/swim-developer/swim-aixm-model.git
cd swim-aixm-model && mvnw.cmd clean install -DskipTests && cd ..

git clone https://github.com/swim-developer/swim-fixm-model-ed254.git
cd swim-fixm-model-ed254 && mvnw.cmd clean install -DskipTests && cd ..

git clone https://github.com/swim-developer/swim-fixm-ffice-model.git
cd swim-fixm-ffice-model && mvnw.cmd clean install -DskipTests && cd ..

rem 3. Framework
git clone https://github.com/swim-developer/swim-developer-framework.git
cd swim-developer-framework && mvnw.cmd clean install -DskipTests && cd ..

rem 4. Extensions
git clone https://github.com/swim-developer/swim-developer-extensions.git
cd swim-developer-extensions && mvnw.cmd clean install -DskipTests && cd ..

rem 5. Validators
git clone https://github.com/swim-developer/swim-developer-validators.git
cd swim-developer-validators && mvnw.cmd clean install -DskipTests && cd ..
```

After this, you can build any service directly, for example:

```bash
git clone https://github.com/swim-developer/swim-digital-notam-consumer.git
cd swim-digital-notam-consumer && mvn clean package -DskipTests
```

For step-by-step tutorials (including creating new services from archetypes), visit **[swim-developer.github.io/tutorials](https://swim-developer.github.io/tutorials.html)**.

## License

All repositories are licensed under [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
