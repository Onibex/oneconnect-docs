<img width="1175" height="431" alt="image" src="https://github.com/user-attachments/assets/53e906b2-d9f2-4633-8392-d48145593fb4" />

# OneConnect

**OneConnect** is a real-time data integration platform that connects SAP systems to modern cloud destinations with minimal latency. It replaces slow, resource-intensive batch jobs with a continuous, event-driven flow of data, so your SAP information becomes instantly available to data lakes, analytics platforms, AI models, and third-party applications, without stressing your SAP core.

This repository is the central documentation hub for the OneConnect suite. It walks you through the platform end to end, from modeling your SAP data all the way to delivering it into your target cloud environment.

---

## The 3 Phases of OneConnect

OneConnect moves your SAP data to its final destination in three simple phases:

~~~
Phase 1: Model  →  Phase 2: Activate  →  Phase 3: Connect
~~~

### Phase 1 — Model: [SAP Data Modeler](./SAP_Data_Modeler)

**Decide what SAP data to extract.** Using a low-code / no-code tool that lives inside your SAP system, you design **SAP Data Products**, business-meaningful entities (like Customer, Sales Order, Delivery, or Invoice) built by joining SAP tables and CDS Views. No ABAP development required.
<img width="1280" height="720" alt="data-modeler-add-table" src="https://github.com/user-attachments/assets/ba896b51-abaf-4d0f-8eed-90aa533b6e3f" />


It also supports the extension of any of the **150+ pre-packaged Foundational Data Products** available in the **OneConnect Data Marketplace**, as well as the creation of fully custom entities tailored to your business needs.

📖 Explore the [SAP Data Modeler documentation](./SAP_Data_Modeler) to learn how to install, configure, and operate it.

---

### Phase 2 — Activate: [Smart Gateway](./Smart_Gateway)

**Where your SAP data is transformed into streams the rest of the world can consume.**

Once your entities are defined in the Data Modeler, the **Smart Gateway** takes over. It's a Kubernetes-based engine that receives data and metadata from SAP and translates them into standard streaming formats: **Apache Kafka topics** and **Avro schemas** managed by the **Confluent Schema Registry**.

The Smart Gateway is the bridge between your SAP world and the modern data ecosystem. It handles high-volume, real-time data flows while remaining cloud-agnostic and horizontally scalable.
<img width="1896" height="1028" alt="smartgateway-overview (1)" src="https://github.com/user-attachments/assets/906fd17b-a146-4ce7-8821-24fb9e8990be" />


**Where the Smart Gateway can run:**

- **[AWS](./Smart_Gateway/AWS)** (EKS) — [BYOC](./Smart_Gateway/AWS/AWS_BYOC_SmartGateway_Architecture.md) / [SaaS](./Smart_Gateway/AWS/AWS_SaaS_SmartGateway_Architecture.md) architecture.
- **[Azure](./Smart_Gateway/Azure)** (AKS) — [BYOC](./Smart_Gateway/Azure/Azure_BYOC_SmartGateway_Architecture.md) / [SaaS](./Smart_Gateway/Azure/Azure_SaaS_SmartGateway_Architecture.md) architecture.
- **GCP** (GKE) — supported through the same [multi-cloud Helm chart](./Smart_Gateway/AWS/SmartGateway_Helm_Chart_AWS.md) used for AWS/Azure.
- **[SAP BTP Kyma](./Smart_Gateway/BTP)** — see the [Kyma deployment guide](./Smart_Gateway/BTP/SmartGateway_BTP_Kyma_Deployment.md).

If you run into an issue while deploying or activating the Smart Gateway, check the [Troubleshooting guide](./Troubleshooting).

📖 Explore the [Smart Gateway documentation](./Smart_Gateway) for architecture guides, deployment manuals, and configuration references.

📝 See what changed in each version in the [Release Notes](./Smart_Gateway/Release_Notes.md), and the current [Known Limitations](./Smart_Gateway/Known_Limitations.md).

💻 Browse the [Smart Gateway source code](#smart-gateway-source-code), one repository per component.

---

### Phase 3 — Connect: Kafka Connectors

**Deliver your data to its final destination.** Once your SAP data is flowing through Kafka topics, **Kafka Connectors** consume those topics and write the data into destinations like Databricks, PostgreSQL, Snowflake, ClickHouse, and more.
<img width="1102" height="896" alt="image" src="https://github.com/user-attachments/assets/e935de3e-255c-48b0-8902-ccb77524efde" />



Onibex offers **Premium Kafka Connectors** that are **Confluent Gold-Verified**, supporting automatic schema evolution, full CDC (INSERT/UPDATE/DELETE), and idempotent writes.

📖 Learn more in the [Premium Connectors documentation](./Technical_Information/04-Premium_Connectors.md).

---

## Smart Gateway Source Code

The Smart Gateway source code is public on GitHub, with one repository per component. Each repository has its own README and license, and the image it builds is public on Docker Hub. The Helm charts set the version of each image: see the [Release Notes](./Smart_Gateway/Release_Notes.md).

### Deployment

| Repository | What it is |
|---|---|
| [oneconnect-deployment](https://github.com/Onibex/oneconnect-deployment) | Helm charts to deploy the Smart Gateway on Kubernetes: AWS (EKS), Azure (AKS) and Google Cloud (GKE), plus Terraform for the AWS infrastructure. Start here to install it. |

### Platform Services

The `oneconnect` Helm chart installs these services once per cluster.

| Repository | What it is | Docker Hub image |
|---|---|---|
| [oneconnect-smartgateway-api-gateway](https://github.com/Onibex/oneconnect-smartgateway-api-gateway) | API gateway (Spring Cloud Gateway): the single entry point, which routes every request and validates the JWT. | [`onibexenjoy/apigateway`](https://hub.docker.com/r/onibexenjoy/apigateway) |
| [oneconnect-smartgateway-auth](https://github.com/Onibex/oneconnect-smartgateway-auth) | Login, users and JWT authentication. | [`onibexenjoy/auth`](https://hub.docker.com/r/onibexenjoy/auth) |
| [oneconnect-smartgateway-builder](https://github.com/Onibex/oneconnect-smartgateway-builder) | Orchestrator: creates the components of each workspace in Kubernetes. | [`onibexenjoy/builder`](https://hub.docker.com/r/onibexenjoy/builder) |
| [oneconnect-smartgateway-frontend](https://github.com/Onibex/oneconnect-smartgateway-frontend) | Web interface of the Smart Gateway (Next.js). | [`onibexenjoy/frontend`](https://hub.docker.com/r/onibexenjoy/frontend) |
| [oneconnect-smartgateway-cwc-back](https://github.com/Onibex/oneconnect-smartgateway-cwc-back) | Catalog backend for the web interface. | [`onibexenjoy/cwcback`](https://hub.docker.com/r/onibexenjoy/cwcback) |
| [oneconnect-smartgateway-email](https://github.com/Onibex/oneconnect-smartgateway-email) | Email notifications: sends the emails that the Auth and Logs services request over HTTP. | [`onibexenjoy/email`](https://hub.docker.com/r/onibexenjoy/email) |
| [oneconnect-smartgateway-logs](https://github.com/Onibex/oneconnect-smartgateway-logs) | Centralized workspace logs and log alerts. | [`onibexenjoy/logs`](https://hub.docker.com/r/onibexenjoy/logs) |
| [oneconnect-smartgateway-metrics](https://github.com/Onibex/oneconnect-smartgateway-metrics) | Workspace metrics. | [`onibexenjoy/metrics`](https://hub.docker.com/r/onibexenjoy/metrics) |
| [oneconnect-smartgateway-database](https://github.com/Onibex/oneconnect-smartgateway-database) | MariaDB schemas and seed data for the platform. | [`onibexenjoy/db-onibex-platform`](https://hub.docker.com/r/onibexenjoy/db-onibex-platform) |

### Workspace Components

For each workspace, the builder creates these components in Kubernetes.

| Repository | What it is | Docker Hub image |
|---|---|---|
| [oneconnect-smartgateway-kafka-producer](https://github.com/Onibex/oneconnect-smartgateway-kafka-producer) | Receives data from SAP over HTTP and publishes it to Apache Kafka. | [`onibexenjoy/producer`](https://hub.docker.com/r/onibexenjoy/producer) |
| [oneconnect-smartgateway-kafka-consumer](https://github.com/Onibex/oneconnect-smartgateway-kafka-consumer) | Creates the sink connectors in Kafka Connect that write the data to its destination. | [`onibexenjoy/consumer`](https://hub.docker.com/r/onibexenjoy/consumer) |
| [oneconnect-smartgateway-kafka-connect](https://github.com/Onibex/oneconnect-smartgateway-kafka-connect) | Recipe for the Kafka Connect image that delivers the data from Kafka topics to the destination platforms. | [`onibexenjoy/onibex-custom-sink-kafka-connectors`](https://hub.docker.com/r/onibexenjoy/onibex-custom-sink-kafka-connectors) |
| [oneconnect-smartgateway-asksap](https://github.com/Onibex/oneconnect-smartgateway-asksap) | Ask SAP producer: streams SAP data into Apache Kafka. | [`onibexenjoy/asksap`](https://hub.docker.com/r/onibexenjoy/asksap) |
| [oneconnect-smartgateway-sap-otel-bridge](https://github.com/Onibex/oneconnect-smartgateway-sap-otel-bridge) | SAP OTel Bridge: sends SAP telemetry to OpenTelemetry. | [`onibexenjoy/sap-otel-bridge`](https://hub.docker.com/r/onibexenjoy/sap-otel-bridge) |

### Other Repositories

| Repository | What it is |
|---|---|
| [oneconnect-smartgateway-loadbalancer](https://github.com/Onibex/oneconnect-smartgateway-loadbalancer) | Netflix Eureka service registry and a Spring Cloud Gateway for a service-discovery topology. The Helm charts do not install it. |

---

## Reference Material

Beyond the three main components, this repository also contains reference material to support your understanding and adoption of OneConnect:

###  [Technical Information](./Technical_Information)

Product-level documentation about OneConnect as a whole, useful for evaluators, architects, and anyone new to the platform. This folder includes:

- **OneConnect Overview:** what OneConnect is, the problems it solves, and the value it delivers.
- **Architecture and Components:** technical breakdown of the platform.
- **Data Marketplace:** 150+ pre-packaged SAP Data Products, ready to deploy.
- **Premium Connectors:** deep dive into the Confluent Gold-Verified connectors.
- **The 15-Hour Business Value Challenge:** the zero-risk PoC offer.
- **Frequently Asked Questions.**

###  [Business Solutions](./Business_Solutions)

Ready-to-run solution stacks and reference architectures that turn the data delivered by OneConnect into real business value on the consumption side (visualization, analytics, alerting). This folder includes:

- Deployment artifacts (configuration as code, container definitions).
- Step-by-step integration manuals.
- Cost and licensing analyses.

###  [Troubleshooting](./Troubleshooting)

Diagnostic guides organized by layer: deployment, authentication, Kafka connectivity, Avro serialization, and end-to-end data flow. Start with the [symptom triage table](./Troubleshooting/README.md#-start-here-symptom-triage) to find the relevant guide.

---

## How to Use This Repository

1. Follow the **three phases** above, in order, to go from modeling your SAP data all the way to seeing it land in its destination: [SAP Data Modeler](./SAP_Data_Modeler) → [Smart Gateway](./Smart_Gateway) (including [Using the Smart Gateway](./Smart_Gateway/Using_the_Smart_Gateway) for day-to-day operation) → [Premium Connectors](./Technical_Information/04-Premium_Connectors.md).
2. Use the **Reference Material** section above whenever you need general product information, ready-to-run business solutions, or help troubleshooting an issue.

All documents are in Markdown (`.md`) format and render directly on GitHub. No downloads needed.

---

## Implementation and Support

OneConnect is free to download and evaluate. When you are ready for production, the team that builds it can help:

- **Implementation:** architecture, deployment on your cloud, and SAP and connector setup.
- **Enterprise support:** direct access to the engineers behind the product.
- **Enablement:** training and best practices for your SAP and data teams.

**Talk to an expert:** [contact@onibex.com](mailto:contact@onibex.com)

---

## Related Solutions

OneConnect is part of the broader Onibex ecosystem. Learn more about our other products:

- **[ASK. Agentic Semantic Knowledge](https://github.com/Onibex/agentic-semantic-knowledge-ask)** — AI-powered semantic querying over your SAP Data Products.
- **[eCommerce 360°](https://github.com/Onibex/ecommerce-docs)** — The B2B/B2C commerce platform natively integrated with SAP.

---

_Maintained by [Onibex](https://github.com/Onibex)._
