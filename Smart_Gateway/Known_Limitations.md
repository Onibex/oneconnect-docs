# Known Limitations: OneConnect Smart Gateway

This page lists the current limitations of the **OneConnect Smart Gateway** installed with the Helm charts 1.1.1 of [oneconnect-deployment](https://github.com/Onibex/oneconnect-deployment), and what to do about each one. It is for the engineers who install and operate the Smart Gateway on AWS or Azure. For the changes in each version, see the [Release Notes](./Release_Notes.md).

---

## Access and network

- **The address of each SAP Link is internal on Amazon EKS.** The builder creates a load balancer for each SAP Link, and on EKS it is internal. SAP reaches it through a private connection to the VPC: a VPN, a peering, a Transit Gateway or AWS Direct Connect.
- **The address of each SAP Link is public on Azure AKS**, even with internal access to the console. The builder creates the load balancers of each SAP Link, and of its Ask SAP and SAP OTel Bridge endpoints, without the annotation of an internal load balancer, so AKS gives each one a public IP address. SAP sends the data to it on port 8080, over HTTP, with the user and password of the SAP Link. If your security policy does not allow it, agree with your network team how to restrict who can reach those addresses before you create SAP Links.
- **The charts do not configure a domain or HTTPS.** The console, the API gateway and the SAP Links use HTTP, on the addresses of their load balancers. Do not turn on the Ingress of the chart (`networking.ingress.enabled`): with it, the builder no longer creates the load balancer of each new SAP Link, and the SAP Link gets no address. Onibex configures a domain and HTTPS as part of an implementation: [contact@onibex.com](mailto:contact@onibex.com).
- **AKHQ, the Kafka web UI, is internal.** Open it with `kubectl port-forward`, as described in the installation guides.
- **The namespaces are fixed:** `oneconnect`, `kafka` and `datasynchub`. The services expect them.

## Default Local Kafka connection

With the variant that installs Kafka, the chart creates the Kafka connection `default-local-kafka` for the default user, `poc@onibex.com`. It points to the Kafka of the cluster, and the console offers it when you create a SAP Link for that user (see [Creating SAP Links](./Using_the_Smart_Gateway/03-Creating_a_SAP_Link.md#using-an-existing-connection)).

- If the last SAP Link that uses it is deleted, the builder deletes the connection too. The next `helm upgrade` creates it again.
- If it is deleted or edited in the console, the next `helm upgrade` creates it again with the values of the chart.
- If a Secret named `poc-onibex.com-default-local-kafka` was created outside Helm, `helm upgrade` fails with `invalid ownership metadata`. Delete that Secret before the upgrade, and the upgrade creates it again.
- If you set `defaultLocalKafka.enabled: false` on an existing installation, the upgrade deletes the Secret of the connection, but the console still lists the connection. Creating a SAP Link with it fails with a message that says it `has no Kubernetes Secret`: choose another connection.

## Kafka connections in use

- **Deleting the last SAP Link that uses a Kafka connection also deletes the connection**, even if an Ask SAP, a Kafka Connect or a connector of another SAP Link still uses it. That component fails the next time it restarts. Before you delete a SAP Link, check that no other component uses its connection.

## Running your own Kafka

- **There is no AKHQ.** Each time the builder creates a Kafka Connect, it logs `Failed to register Connect in AKHQ config`. It does not affect anything else.
- **Switching between the two variants is a reinstallation.** To move from the variant with Kafka to your own Kafka, or back, uninstall OneConnect and install the other variant. The SAP Links and their data are lost.

## Emails

- **The links in the emails** (password reset and user registration) point to `PENDING` until you run the upgrade of the [AWS](./AWS/SmartGateway_Helm_Chart_AWS.md#upgrade) or [Azure](./Azure/SmartGateway_Helm_Chart_Azure.md#upgrade) guide, with the address of the console. The link of the registration email starts with `https`: open it with `http`.

## Container images

- **Docker Hub limits the pulls without an account** per public IP address ([Docker Hub usage and limits](https://docs.docker.com/docker-hub/usage/)). If many nodes share one public IP address, or after several reinstallations in a row, pods can show `toomanyrequests`. Wait and retry, or pull with your own Docker Hub account: add `dockerHub.createSecret: true`, `dockerHub.username` and `dockerHub.token` to `charts/oneconnect/secrets.local.yaml`, and run the upgrade of the installation guide. See [Troubleshooting: image pulls](../Troubleshooting/02-Deployment_and_Installation.md#2-imagepullbackoff--errimagepull).

## DataSyncHub

- **DataSyncHub is not available in the charts 1.1.x.** It is off by default (`services.datasynchub.enabled: false`). The chart still creates its `datasynchub` namespace and a 10 GiB volume claim, `st-datasynchub`. On AWS and Azure the claim stays `Pending` and no disk is created, because their storage classes wait for a pod that uses it.

## OpenTelemetry collector

- **The collector sends traces and logs to Jaeger and Loki, which the charts do not install.** The Producer, Consumer, Ask SAP and SAP OTel Bridge pods are configured to send OpenTelemetry data to `otel-collector`, which forwards the traces to `jaeger` and the logs to `loki`, in an `observability` namespace. Without them, the log of `otel-collector` repeats `Exporting failed` with `no such host`, and those traces and logs are dropped. The console does not use them: its logs, including the SAP events that Traceability receives, come from the Logs service. You can ignore those messages.

## Azure Cloud Shell

- **An ephemeral session deletes your files when it ends.** In a Cloud Shell session without a storage account, all the files you saved are deleted when the session ends, and a session ends after 20 minutes without activity ([ephemeral sessions](https://learn.microsoft.com/en-us/azure/cloud-shell/get-started/ephemeral), [time limit](https://learn.microsoft.com/en-us/azure/cloud-shell/faq-troubleshooting)). That includes the cloned repository and the two `secrets.local.yaml` files, which every upgrade needs. Keep a copy of both files outside Cloud Shell, or use a session with a storage account ([Persist files in Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/cloud-shell/persisting-shell-storage)).

## Google Cloud (GKE)

- The charts include `values-gcp.yaml` for Google Kubernetes Engine, but there is no installation guide yet. For an installation on GKE, contact [contact@onibex.com](mailto:contact@onibex.com).
