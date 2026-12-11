# Release Notes: OneConnect Smart Gateway

This page lists the changes in each version of the **OneConnect Smart Gateway**, for the engineers who install and upgrade it. The versions are those of the Helm charts `oneconnect` and `kafka-platform` in [oneconnect-deployment](https://github.com/Onibex/oneconnect-deployment), and each chart version sets the version of every container image. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the dates use the `YYYY-MM-DD` format.

For the current limitations, see [Known Limitations](./Known_Limitations.md).

---

## [1.1.1] - 2026-12-10

### Added

- The chart sets the passwords of the two default accounts of the console, `administrator@oneconnect.com` and `poc@onibex.com`, from two new required values: `defaultAccounts.adminPassword` and `defaultAccounts.defaultUserPassword`. To change a password, change its value and run `helm upgrade`. See [Adding New Users](./Using_the_Smart_Gateway/02-Adding_New_Users.md).

### Changed

- The images are public on Docker Hub, and the charts pull them without an account: `dockerHub.createSecret` is `false` by default. To pull with your own Docker Hub account, set `dockerHub.createSecret: true`; `dockerHub.username` and `dockerHub.token` are then required.
- After the installation, Helm shows the address of the console on AWS too, which account to log in with, and where to find the upgrade command.
- **To upgrade from 1.1.0,** add `defaultAccounts.adminPassword` and `defaultAccounts.defaultUserPassword` to `charts/oneconnect/secrets.local.yaml` before you run `helm upgrade`. The two accounts keep their previous password until that upgrade.

The images are the same as in 1.1.0.

## [1.1.0] - 2026-12-04

### Added

- The first release of the Smart Gateway from its public repositories on GitHub. The charts install these images from Docker Hub, and each tag links to its source code:

  | Component | Image | Tag |
  |---|---|---|
  | API gateway | [`onibexenjoy/apigateway`](https://hub.docker.com/r/onibexenjoy/apigateway) | [`v1.4.0`](https://github.com/Onibex/oneconnect-smartgateway-api-gateway/releases/tag/v1.4.0) |
  | Auth | [`onibexenjoy/auth`](https://hub.docker.com/r/onibexenjoy/auth) | [`v1.4.0`](https://github.com/Onibex/oneconnect-smartgateway-auth/releases/tag/v1.4.0) |
  | Builder | [`onibexenjoy/builder`](https://hub.docker.com/r/onibexenjoy/builder) | [`v1.9.0`](https://github.com/Onibex/oneconnect-smartgateway-builder/releases/tag/v1.9.0) |
  | Web console | [`onibexenjoy/frontend`](https://hub.docker.com/r/onibexenjoy/frontend) | [`v2.10.0`](https://github.com/Onibex/oneconnect-smartgateway-frontend/releases/tag/v2.10.0) |
  | Catalog backend | [`onibexenjoy/cwcback`](https://hub.docker.com/r/onibexenjoy/cwcback) | [`v1.3.0`](https://github.com/Onibex/oneconnect-smartgateway-cwc-back/releases/tag/v1.3.0) |
  | Email | [`onibexenjoy/email`](https://hub.docker.com/r/onibexenjoy/email) | [`v1.3.0`](https://github.com/Onibex/oneconnect-smartgateway-email/releases/tag/v1.3.0) |
  | Logs | [`onibexenjoy/logs`](https://hub.docker.com/r/onibexenjoy/logs) | [`v1.4.0`](https://github.com/Onibex/oneconnect-smartgateway-logs/releases/tag/v1.4.0) |
  | Metrics | [`onibexenjoy/metrics`](https://hub.docker.com/r/onibexenjoy/metrics) | [`v1.2.0`](https://github.com/Onibex/oneconnect-smartgateway-metrics/releases/tag/v1.2.0) |
  | Database (MariaDB 12.3.3) | [`onibexenjoy/db-onibex-platform`](https://hub.docker.com/r/onibexenjoy/db-onibex-platform) | [`v1.2.0`](https://github.com/Onibex/oneconnect-smartgateway-database/releases/tag/v1.2.0) |
  | Producer, for each SAP Link | [`onibexenjoy/producer`](https://hub.docker.com/r/onibexenjoy/producer) | [`v1.6.0`](https://github.com/Onibex/oneconnect-smartgateway-kafka-producer/releases/tag/v1.6.0) |
  | Consumer, for each SAP Link | [`onibexenjoy/consumer`](https://hub.docker.com/r/onibexenjoy/consumer) | [`v3.5.0`](https://github.com/Onibex/oneconnect-smartgateway-kafka-consumer/releases/tag/v3.5.0) |
  | Ask SAP | [`onibexenjoy/asksap`](https://hub.docker.com/r/onibexenjoy/asksap) | [`v1.2.0`](https://github.com/Onibex/oneconnect-smartgateway-asksap/releases/tag/v1.2.0) |
  | SAP OTel Bridge | [`onibexenjoy/sap-otel-bridge`](https://hub.docker.com/r/onibexenjoy/sap-otel-bridge) | [`v1.3.0`](https://github.com/Onibex/oneconnect-smartgateway-sap-otel-bridge/releases/tag/v1.3.0) |
  | Kafka Connect, for each SAP Link | [`onibexenjoy/onibex-custom-sink-kafka-connectors`](https://hub.docker.com/r/onibexenjoy/onibex-custom-sink-kafka-connectors) | `2.0.2` |

- Third-party components: Apache Kafka 4.2.0 in KRaft mode, Confluent Schema Registry 7.6.0, AKHQ 0.27.0 and the OpenTelemetry Collector 0.162.0. The installation guides install the Strimzi operator 0.51.0.
- The Kafka connection `default-local-kafka`, which the chart creates so that the first SAP Link can use the Kafka of the cluster without any setup. See [Known Limitations](./Known_Limitations.md#default-local-kafka-connection).
- Terraform for the Amazon EKS cluster, in a new VPC or in a VPC you already have ([#2](https://github.com/Onibex/oneconnect-deployment/pull/2)).
- The chart includes DataSyncHub, off by default. See [Known Limitations](./Known_Limitations.md#datasynchub).

### Fixed

- Creating a SAP Link with a Kafka connection whose Kubernetes Secret is missing returns a clear error, instead of creating pods that cannot start ([5ae31e1](https://github.com/Onibex/oneconnect-smartgateway-builder/commit/5ae31e1)). If Kubernetes does not answer the check, the error asks you to try again in a few minutes ([b1dea8d](https://github.com/Onibex/oneconnect-smartgateway-builder/commit/b1dea8d)).
- The database image no longer loads demo data by default, so a new installation does not list a demo SAP Link and Kafka connection that cannot work ([477a5e6](https://github.com/Onibex/oneconnect-smartgateway-database/commit/477a5e6)).
- Metrics no longer fail or lose counts when several Producers or Consumers report at the same time ([338e7e3](https://github.com/Onibex/oneconnect-smartgateway-metrics/commit/338e7e3)).
- The dashboard counts the requests, the bytes and the errors of the asynchronous endpoint that SAP uses ([0efc43c](https://github.com/Onibex/oneconnect-smartgateway-kafka-producer/commit/0efc43c)).
- The `kafka-platform` chart installs on Azure with an internal load balancer for AKHQ ([44b2f92](https://github.com/Onibex/oneconnect-deployment/commit/44b2f92)).

[1.1.1]: https://github.com/Onibex/oneconnect-deployment/pull/4
[1.1.0]: https://github.com/Onibex/oneconnect-deployment/pull/1
