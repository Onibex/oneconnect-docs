# Smart Gateway

Documentation and manuals for **Onibex's Smart Gateway**.

---

## 📚 Contents

This folder is organized into two kinds of guides: **deploying** the Smart Gateway infrastructure, and **using** it once it's running.

### Deployment guides (infrastructure)

Step-by-step guides for installing and configuring the Smart Gateway on a given cloud platform. Each one walks you through the prerequisites, deployment process, and initial configuration required to get the Smart Gateway up and running in that environment.

- ☁️ [**AWS**](./AWS/) — Amazon EKS (BYOC and SaaS architectures, Helm chart guide)
- 🔷 [**Azure**](./Azure/) — Azure AKS (BYOC and SaaS architectures, Helm chart guide)
- 🟦 [**BTP**](./BTP/) — SAP Business Technology Platform / Kyma (Cloud Connector deployment)
- 🟡 **GCP** — Google Cloud GKE. Supported through the same multi-cloud Helm chart used for AWS/Azure (see [Known Limitations](./Known_Limitations.md#google-cloud-gke)), but a dedicated GCP architecture guide is not yet published.

Before installing on AWS or Azure, check the [Installation Requirements](./Installation_Requirements.md): the decisions to make, the permissions and quotas, the network ports and the SAP side.

See [Minimum_Requirements.md](./Minimum_Requirements.md) for the infrastructure sizing reference across all four platforms.

For the changes in each version, see the [Release Notes](./Release_Notes.md). For the current limitations and what to do about them, see [Known Limitations](./Known_Limitations.md).

The source code of each component is public: see [Smart Gateway Source Code](#smart-gateway-source-code).

### Usage guide (day-to-day operation)

Once the Smart Gateway is deployed and reachable, this is where you configure it: users, SAP Links, Kafka Connect, connectors, logs, and alerts.

- 🛠️ [**Using the Smart Gateway**](./Using_the_Smart_Gateway/) — adding users, creating SAP Links, configuring Kafka Connect and connectors, granting access, working with logs, traceability, and email alerts.

---

## Introduction

The **Onibex OneConnect Smart Gateway** is the integration engine of the OneConnect suite, built on **Kubernetes** for cloud-native scalability and portability. It receives data and metadata from the SAP Data Modeler and translates them into **Kafka schemas and topics**, serializing the payloads in **Avro** format for downstream consumption.

The Smart Gateway is deployable across all major cloud platforms (**AWS EKS**, **Azure AKS**, **Google Cloud GKE**, and **SAP BTP**), and provides a complete web-based control panel for monitoring, administration, and observability of all connected SAP systems and Kafka topics.

The table below outlines key features of the **Smart Gateway**, showcasing out-of-the-box functionalities that support user management, system monitoring, SAP connectivity, and real-time data operations.

| No | Function | Description |
|---|---|---|
| 1 | Kubernetes-Native Architecture | The Smart Gateway is built on **Kubernetes**, ensuring cloud-native scalability, high availability, and portability across environments. |
| 2 | Multi-Cloud Deployment | Deploys seamlessly on **AWS EKS**, **Azure AKS**, **Google Cloud GKE**, and **SAP BTP** through a unified Helm Chart. |
| 3 | Kafka Topic and Schema Generation | Automatically translates SAP data and metadata received from the Data Modeler into **Kafka topics** and **Schema Registry** entries, ready for downstream consumption. |
| 4 | Avro Serialization | All Kafka payloads are serialized in **Apache Avro** format, ensuring compact, schema-aware messages that are compatible with Confluent and standard Kafka ecosystems. |
| 5 | Visual Dashboard for Metrics | Incorporates a visual dashboard that displays metrics such as data processed, average API latency, requests, and errors. Users can filter this data by specific dates. |
| 6 | Warnings, Errors, and Logs Alerts Dashboard | Features a dedicated dashboard for warnings, errors, and log alerts, providing an easy way to detect and address specific issues in real time. |
| 7 | Multiple Users Management | Allows multiple users to log in to the platform and manage their own SAP Connectors, with role-based access. |
| 8 | Multiple Email Subscriptions for Log Alerts | Multiple email subscriptions can be set up for specific workspaces, enabling proactive monitoring and alert notifications. |
| 9 | Admin Panel: Customer Account Management | Features an admin panel that allows the creation of accounts for specific clients and the setup of custom workspaces. Admins can modify, delete, and create customer accounts with ease.<br><br>**Admin Panel Features:**<br>1. **Account Management:** Modify, delete, and create customer accounts.<br>2. **SAP Connector Creation:** Set up specific workspaces for each customer. |
| 10 | Endpoint Configuration to Connect with SAP | Once a SAP Connector is created, the Smart Gateway automatically generates an endpoint configuration that can be seamlessly set up in SAP using the **SM59** transaction. |
| 11 | Topics Visualization | Visualize the topics processed on Kafka, including information about possible errors and the timestamp of the last update. |
| 12 | Log Filters and Download | Provides filters to easily navigate log data by date, level, and category. Users can download logs in Excel format for further analysis. |
| 13 | Data Refresh | Data is automatically updated every **10 seconds** to reflect new incoming information from the connected SAP systems. |
| 14 | Data SyncHub | Visualize the consumption of each connector and the number of active data assets per month, enabling capacity planning and usage tracking. **Not available in the Helm charts 1.1.x:** see [Known Limitations](./Known_Limitations.md#datasynchub). |
| 15 | Real-Time Inserts, Updates, and Deletes | Propagates all SAP data changes (**INSERT**, **UPDATE**, **DELETE**) downstream in real time, eliminating the reconciliation issues typical of batch-based integrations. |
| 16 | Compatibility with Premium Kafka Connectors | Works natively with the **OneConnect Premium Kafka Connectors** (Confluent-Gold Verified) to deliver data into **Databricks**, **Snowflake**, and **ClickHouse**. |

---

## Smart Gateway Source Code

The Smart Gateway source code is public on GitHub, with one repository per component. Each repository has its own README and license, and the image it builds is public on Docker Hub. The Helm charts set the version of each image: see the [Release Notes](./Release_Notes.md).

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
