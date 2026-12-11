# Requirements Manual: Multi-Cloud Kubernetes POC
 
This manual defines the **minimum infrastructure requirements** to deploy a Proof of Concept (POC) on managed Kubernetes across the major cloud providers, including SAP Business Technology Platform (BTP).
 
The POC is designed to validate OneConnect functionality with a compact, cost efficient Kubernetes cluster. For production deployments, refer to the corresponding cloud specific deployment guides.

For the decisions, permissions, quotas and network ports needed before installing on AWS or Azure, see [Installation Requirements](./Installation_Requirements.md).
 
> ⚠️ **Disclaimer:** The specifications in this manual reflect a **small** instance size, sufficient for a Proof of Concept only. In production environments, instance size may vary depending on the volume of data to be processed.
 
---
 
## AWS (EKS)
 
| Component | AWS Service | Specification |
|---|---|---|
| **Worker nodes** | EC2 `m6a.xlarge` | 2 nodes, 4 vCPU / 16 GB RAM each. |
| **Control plane** | Amazon EKS | Managed control plane. |
| **Storage** | EBS `gp3` SSD | 260 GiB with the Terraform of the repository: two 100 GiB node disks and 60 GiB of persistent volumes (database 20 GiB, DataSyncHub 10 GiB and Kafka 30 GiB). |
| **Networking** | NAT Gateway, Load Balancer | NAT Gateway, Load Balancer, data transfer, and associated network consumption. |
 
---
 
## Azure (AKS)
 
| Component | Azure Service | Specification |
|---|---|---|
| **Worker nodes** | VM `Standard_D4ds_v5` | 2 nodes, 4 vCPU / 16 GB RAM each. |
| **Control plane** | Azure Kubernetes Service (AKS) | Managed control plane. |
| **Storage** | Managed Disk (Premium SSD) | 60 GiB of persistent volumes (database 20 GiB, DataSyncHub 10 GiB and Kafka 30 GiB), plus the OS disk of each node. |
| **Networking** | NAT Gateway, Azure Load Balancer | NAT Gateway, Load Balancer, data transfer, and associated network consumption. |
 
---
 
## GCP (GKE)
 
| Component | GCP Service | Specification |
|---|---|---|
| **Worker nodes** | Compute Engine `n2d-standard-4` | 2 nodes, 4 vCPU / 16 GB RAM each. |
| **Control plane** | Google Kubernetes Engine (GKE) | Managed control plane. |
| **Storage** | Persistent Disk SSD | 60 GiB of persistent volumes (database 20 GiB, DataSyncHub 10 GiB and Kafka 30 GiB), plus the OS disk of each node. |
| **Networking** | Cloud NAT, Cloud Load Balancing | NAT Gateway, Load Balancer, data transfer, and associated network consumption. |
 
---
 
## Total Resources per Environment (AWS, Azure, GCP)
 
Regardless of the cloud provider chosen, the POC cluster will provide the following aggregate resources:
 
| Resource | Value |
|---|---|
| **Total nodes** | 2 |
| **Total vCPUs** | 8 |
| **Total RAM** | 32 GB |
| **Control plane** | Fully managed by the cloud provider |

---

## Capacity per SAP Link

These figures are the Kubernetes resource requests of the Helm charts 1.1.1 with their default values, the same on AWS, Azure and GCP. The limits are higher. Use them to check that the nodes have room for the SAP Links you plan.

| What runs | CPU requested | Memory requested |
|---|---|---|
| The platform (`oneconnect` chart, with DataSyncHub off) | 0.95 vCPU | 3.8 GiB |
| Kafka, Schema Registry and AKHQ (`kafka-platform` chart, without the Strimzi operator) | 0.85 vCPU | 2.75 GiB |
| Each SAP Link with the default Advanced Settings: 3 Producer and 3 Consumer pods, each one requesting 250m of CPU and 300 MiB of memory | 1.5 vCPU | 1.76 GiB |
| The Kafka Connect of a SAP Link, when you configure it | 0.25 vCPU | 1 GiB |

To fit more SAP Links, add nodes, or lower the **Advanced Settings** of each SAP Link (see [Creating SAP Links](./Using_the_Smart_Gateway/03-Creating_a_SAP_Link.md#stage-4-advanced-settings)).
 
---
 
## SAP BTP (Kyma)
 
The **OneConnect Smart Gateway** is deployed on Kubernetes within the Kyma runtime. It receives data and metadata from the SAP Data Modeler, translates them into Kafka Schemas and Topics, and serializes messages in **Avro** format. It is the only SAP verified technology capable of extracting real time data and metadata from SAP.
 
#### T-Shirt Sizing Options
 
| T-Shirt Size | vCPU per Node | RAM per Node (GB) | Virtual Machines | Standard Storage / Cluster's Snapshots (GB) | Nodes Capacity Units (CU) | Storage Capacity Units (CU) |
|---|---|---|---|---|---|---|
| **X-Small** | 2 | 8 | 3 | 128 | 777.60 | 115.20 |
| **Small** | 4 | 16 | 4 | 256 | 1,382.40 | 230.40 |
 
> 💡 **Recommendation:** The selection of the T-Shirt size will depend on the number of records that will be processed during the BVC. For the initial steps of the Proof of Concept, we recommend selecting the **X-Small** or **Small** size.
 
---
 
## Cost Estimation
 
> ℹ️ For an economic estimate, use each provider's official pricing calculator:
>
> - **AWS Pricing Calculator:** [https://calculator.aws](https://calculator.aws)
> - **Azure Pricing Calculator:** [https://azure.microsoft.com/pricing/calculator](https://azure.microsoft.com/pricing/calculator)
> - **Google Cloud Pricing Calculator:** [https://cloud.google.com/products/calculator](https://cloud.google.com/products/calculator)
> - **SAP BTP Estimator:** [https://www.sap.com/products/technology-platform/pricing.html](https://www.sap.com/products/technology-platform/pricing.html)
 
---
 
## Additional Support
 
For specific data or sizing questions for your scenario, please contact the Onibex team at [contact@onibex.com](mailto:contact@onibex.com).
