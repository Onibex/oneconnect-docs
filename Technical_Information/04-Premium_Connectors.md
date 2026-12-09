# OneConnect Premium Kafka Connectors

## What Are the Premium Kafka Connectors?

The **OneConnect Premium Kafka Connectors** are the three Onibex sink connectors that carry the **Verified Gold** badge on [Confluent Hub](https://www.confluent.io/hub/): **Snowflake**, **Databricks**, and **ClickHouse**. They deliver SAP data from Kafka topics into these platforms in real time.

These connectors complete the OneConnect data flow. After the SAP Data Modeler extracts data from SAP and the Smart Gateway translates it into Avro-serialized Kafka topics, a sink connector running in Kafka Connect writes that data into the target platform.

OneConnect can also deliver data to other destinations, with another Onibex connector and with connectors from other vendors. See [Other Destinations](#other-destinations).

---

## Premium Kafka Connectors

| Destination | Connector Class | Confluent Hub | Primary Use Case |
|---|---|---|---|
| **Snowflake** | `com.onibex.connect.datalake.jdbc.OnibexSnowflakeSinkConnector` | [Onibex Snowflake Sink Connector](https://www.confluent.io/hub/onibex/snowflake-sink-connector) | Cloud data warehouse, business intelligence, enterprise reporting. |
| **Databricks** | `com.onibex.connect.databricks.jdbc.OnibexDataLakeSinkConnector` | [Onibex Databricks Sink Connector](https://www.confluent.io/hub/onibex/onibex-databricks-sink-connector) | Data lakehouse, AI/ML workloads, advanced analytics. |
| **ClickHouse** | `io.confluent.connect.jdbc.JdbcSinkConnector` | [Onibex ClickHouse Sink Connector](https://www.confluent.io/hub/onibex/clickhouse-sink-connector) | Real-time OLAP, operational dashboards, high-throughput analytics. |

> ℹ️ ClickHouse uses the JDBC sink connector class from the JDBC connector package that Onibex ships with OneConnect. That package includes the ClickHouse JDBC driver and the Onibex ClickHouse dialect.

### Confluent Verified Gold

Confluent Hub is Confluent's marketplace for Kafka connectors. Each of the three Premium Kafka Connectors carries the **Verified Gold** badge there: you can check it on the connector's Confluent Hub page, linked in the table above.

---

## Key Features

The manual of each Premium Kafka Connector documents these features:

| Feature | Snowflake | Databricks | ClickHouse |
|---|---|---|---|
| **Table and column auto-creation** | ✅ | ✅ | ✅ |
| **Schema evolution** | ✅ | ✅ | ✅ |
| **INSERT, UPSERT, and DELETE** | ✅ | ✅ | ✅ |
| **Idempotent writes** | ✅ | ✅ | ✅ |
| **Confluent Schema Registry (Avro)** | ✅ | ✅ | ✅ |
| **OAuth 2.0 authentication** | | ✅ | |

### Table and Column Auto-Creation and Evolution

With `auto.create` and `auto.evolve` enabled, the connectors:

- Create missing tables in the destination, named after the Kafka topics.
- Add new columns to existing tables when the record schema evolves.

> ℹ️ This reduces manual DDL maintenance when SAP entities are extended. Auto-created tables do not include partitioning or primary key clauses: if you need them, add them with `ALTER TABLE`.

### INSERT, UPSERT, and DELETE

Instead of only appending records, the Premium Kafka Connectors support:

| Operation | Behavior |
|---|---|
| **INSERT** | New records are appended to the target table. This is the default mode. |
| **UPSERT** | A new row is added, or the existing row is updated when its primary key already exists. |
| **DELETE** | A record with a null value deletes the matching row, when `delete.enabled` is on and the primary key comes from the record key. |

With UPSERT and DELETE, the destination reflects the current state of the SAP data instead of an append-only history.

### Idempotent Writes

In UPSERT mode, writes are **idempotent**: if the same Kafka message is delivered more than once (for example, after a retry or a restart), the result in the destination is the same as a single delivery.

### Schema Registry Integration

The connectors read Avro keys and values through the **Confluent Schema Registry**, where the Smart Gateway registers the schemas of your SAP entities. The Schema Registry is also what drives table auto-creation and schema evolution.

### OAuth 2.0 Authentication (Databricks)

The Databricks connector can authenticate to Databricks with an **OAuth 2.0** access token.

---

## Other Destinations

### Other Onibex Connectors

These Onibex connectors do not carry a Confluent verification badge.

<!-- D-05 PENDING (decided at the checkpoint, before any push): keep or remove the PostgreSQL Stored Procedure row. Remove this comment either way. -->
| Destination | Connector Class | Notes |
|---|---|---|
| **DB2** | `com.onibex.connect.db2.jdbc.Db2SinkConnector` | Requires the IBM DB2 JDBC driver, which is not included and must be provided by the user. |
| **PostgreSQL Stored Procedure** | `com.connector.postgresql.connector.PostgresqlStoredProcedureSourceConnector` | Source connector: reads PostgreSQL change events and orchestrates the execution of stored procedures. |

### Third-Party Connectors

OneConnect can also deliver data to these destinations with connectors built and maintained by other vendors. Their features, documentation, and licenses are those of each vendor.

| Destination | Connector Class | Author |
|---|---|---|
| **SQL Server**, **PostgreSQL**, **Presto** | `io.confluent.connect.jdbc.JdbcSinkConnector` (JDBC Sink, which includes these drivers) | Confluent |
| **Amazon S3** | `io.confluent.connect.s3.S3SinkConnector` | Confluent |
| **BigQuery** | `com.wepay.kafka.connect.bigquery.BigQuerySinkConnector` | WePay |
| **Google Cloud Storage** | `io.aiven.kafka.connect.gcs.GcsSinkConnector` | Aiven |
| **HTTP** | `io.aiven.kafka.connect.http.HttpSinkConnector` | Aiven |
| **Microsoft Fabric** | `com.microsoft.azure.kusto.kafka.connect.sink.KustoSinkConnector` (Azure Data Explorer, Kusto) | Microsoft |
| **Iceberg** | `org.apache.iceberg.connect.IcebergSinkConnector` | Apache Iceberg |

---

## Why This Matters

Traditional SAP to cloud integrations often fall short in one or more areas. The table below shows how the Premium Kafka Connectors close those gaps.

| Common Limitation | How the Premium Kafka Connectors Solve It |
|---|---|
| Append-only architecture loses update and delete semantics | INSERT, UPSERT, and DELETE support |
| Manual schema migrations break pipelines | Table auto-creation and schema evolution |
| Duplicates after retries | Idempotent writes in UPSERT mode |

Together with the Smart Gateway, they give your SAP data a real-time path into Snowflake, Databricks, and ClickHouse.

---

## Implementation and Support

OneConnect is free to download and evaluate. When you are ready for production, the team that builds it can help:

- **Implementation:** architecture, deployment on your cloud, and SAP and connector setup.
- **Enterprise support:** direct access to the engineers behind the product.
- **Enablement:** training and best practices for your SAP and data teams.

**Talk to an expert:** [contact@onibex.com](mailto:contact@onibex.com)
