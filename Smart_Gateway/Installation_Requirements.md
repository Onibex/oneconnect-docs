# Installation Requirements: Smart Gateway on AWS and Azure

This page lists what you need before installing the **OneConnect Smart Gateway** in your own cloud, on AWS or Azure: the decisions to make, the permissions and quotas, the network ports and the SAP side. It is for the cloud, network and SAP teams that prepare the installation, whether your team runs it with the [AWS](./AWS/SmartGateway_Helm_Chart_AWS.md) or [Azure](./Azure/SmartGateway_Helm_Chart_Azure.md) guide or Onibex runs it for you.

The installation uses a managed Kubernetes cluster in your account and deploys the Smart Gateway components on it. The sizes on this page are for a proof of concept (POC); for production, the size depends on the volume of data. See also [Minimum Requirements](./Minimum_Requirements.md).

Reference times:

- The infrastructure takes 15 to 20 minutes to create.
- The Smart Gateway components take about 20 minutes more.
- The connectivity with SAP depends on your network team.

---

## 1. Decisions to make first

| Decision | What to define | Why it matters |
|---|---|---|
| **Cloud and region** | AWS or Azure, and the region | The region is fixed. Changing it later means reinstalling |
| **Network range** | A private range, ideally a `/16` and at least a `/20`, that none of your networks use. On AWS, the Terraform uses `10.150.0.0/16` unless you choose another: confirm that none of your networks use it. **On AWS, if your policy does not allow a new VPC or a range that large**, the installation can use a VPC you already have, with no new range ([section 2](#2-on-aws)) | If it overlaps your networks, SAP cannot reach the cluster through a VPN or a peering |
| **Type of access** | Internal (recommended) or public | **Internal:** reached only from your private network, which must be connected to the network of the cluster (VPN, peering, Transit Gateway or ExpressRoute). **Public:** reached from the internet. **On AWS, the address of each SAP Link is internal in both cases** (see [Known Limitations](./Known_Limitations.md#access-and-network)). **On Azure, it is public in both cases** (see [section 3](#3-on-azure)) |
| **Domain and HTTPS** (optional) | The domain or subdomain, and who issues the certificate | The Helm charts 1.1.x do not configure them. Onibex configures them as part of an implementation; they need a DNS record and a certificate. See [Known Limitations](./Known_Limitations.md#access-and-network) |
| **Contacts** | The people in charge of the cloud, the network and SAP | To coordinate access, connectivity and the SAP configuration |

---

## 2. On AWS

**Access**

- An IAM user or role with administrator permissions in the account, **able to create IAM roles**. It creates the network, the cluster and the roles that the components need.
- **Where to run Terraform:** AWS CloudShell in the chosen region, with nothing to install, or a workstation with Terraform 1.5 or later and the AWS CLI.

**Quotas in the region**, over what the account already uses there:

- Standard On-Demand vCPUs (families A, C, D, H, I, M, R, T and Z): 8 free, or 16 to grow to 4 nodes. The instances already running in the region use part of the quota; the Service Quotas console shows its utilization.
- One free Elastic IP address, for the NAT gateway. It is not needed with a VPC of yours. The addresses that AWS manages for a service, such as a load balancer, do not use the quota: count only those without `ServiceManaged`.

```bash
aws service-quotas get-service-quota --region <region> --service-code ec2 --quota-code L-1216C47A --query Quota.Value   # vCPUs
aws service-quotas get-service-quota --region <region> --service-code ec2 --quota-code L-0263D0A3 --query Quota.Value   # Elastic IP addresses
aws ec2 describe-addresses --region <region> --query 'length(Addresses[?ServiceManaged==null])'                       # Elastic IP addresses in use
```

**What gets created**

- A VPC with private and public subnets in 3 availability zones, and a NAT gateway. With a VPC of yours, nothing is created in the network: only a tag is added to the node subnets.
- An EKS cluster, in a version under standard AWS support.
- 2 `m6a.xlarge` nodes (4 vCPU and 16 GiB each), which can scale to 4, with encrypted 100 GiB disks.
- Encrypted `gp3` storage and the AWS Load Balancer Controller.
- The resources that Terraform creates carry the tags `Project=OneConnect-SmartGateway` and `Customer=<your company>`. The disks of the nodes and the volumes that Kubernetes creates do not.

**With a VPC of yours**

- The VPC, with DNS resolution and DNS hostnames enabled.
- **A private subnet for the nodes**, with outbound internet access through a NAT gateway. Every node, every component and every internal load balancer takes an IP address from it:
  - a `/26` is enough for the platform and 2 SAP Links;
  - for more SAP Links, a `/25` or a larger subnet is needed.
- **Subnets for the EKS control plane** in at least 2 availability zones, with 6 free IP addresses each. A `/28` is enough.
- Permission to add the tag `kubernetes.io/role/internal-elb=1` to the node subnets.

**With an EKS cluster you already have**, instead of creating one with the Terraform, the charts expect:

- at least 2 nodes with 4 vCPU and 16 GiB each, for example `m6a.xlarge`;
- the EBS CSI driver and a StorageClass named `gp3`. `values-aws.yaml` uses that name for the database, DataSyncHub and Kafka volumes;
- the AWS Load Balancer Controller, which creates the Network Load Balancers of `values-aws.yaml`, and subnets tagged for it: `kubernetes.io/role/internal-elb=1` for internal load balancers and `kubernetes.io/role/elb=1` for public ones;
- outbound internet access from the nodes, usually through a NAT gateway, to pull the container images.

**If you have security policies**, define them before the installation ([details](https://github.com/Onibex/oneconnect-deployment/blob/main/terraform/aws/README.md#security-policies-of-the-customer)):

- **Your own KMS key to encrypt the disks:** the installation needs its ARN. It must be a symmetric key in the region, and its policy must let the identity of the installation create grants on it.
- **IMDSv2 required:** the nodes already use it.
- **A policy (SCP) that does not allow creating launch templates:** the installation adapts to it.

**After the installation**

- **The Terraform state file** stays where Terraform ran: download it from CloudShell, or keep it on the workstation. Without it, the infrastructure cannot be changed or deleted, and it contains sensitive data. Keep it in a safe place that your team controls.
- **The endpoint of the cluster API** is reachable from the internet for the installation, always with IAM authentication. It can be restricted to your IP ranges afterwards.

---

## 3. On Azure

**Access**

- An account in your Microsoft Entra ID tenant (member or guest), with MFA if your policy requires it.
- **Azure Cloud Shell**, with an ephemeral session or with a storage account.

**Roles, depending on who creates the cluster**

| If the cluster is created by... | Roles | Scope |
|---|---|---|
| Your team | *Azure Kubernetes Service Cluster User Role* and *Azure Kubernetes Service RBAC Cluster Admin* (or *Azure Kubernetes Service Cluster Admin Role* if the AKS uses local accounts), plus *Reader* | The AKS resource. *Reader*, on its resource group |
| Onibex | *Contributor* and *Role Based Access Control Administrator* | A dedicated resource group, in the chosen region |

**AKS specification, if your team creates it**

- A Kubernetes version supported by Azure.
- 2 `Standard_D4ds_v5` nodes (4 vCPU and 16 GiB each).
- Azure CNI (overlay) networking and a Standard load balancer.
- Outbound internet access through a NAT gateway.
- The `managed-premium` storage class, which AKS includes.

**Quotas in the region**

- vCPUs of the Standard DDSv5 family: at least 8, or 16 to grow.

**Policies that can block the installation**

- If your tenant disables the local accounts of AKS, access goes through Microsoft Entra ID, with `kubelogin`.
- Public IP addresses must be allowed: for the NAT gateway, for one load balancer per SAP Link and, with public access, for the load balancers of the console and the API gateway. On AKS, the load balancer of each SAP Link gets a public IP address even with internal access: SAP sends the data to it on port 8080, with the user and password of the SAP Link.

---

## 4. Network and ports

| Source | Destination | Port | Purpose |
|---|---|---|---|
| Users | Web console | 5050/TCP | The Smart Gateway console |
| Users' browser | API gateway | 9000/TCP | The console calls the gateway directly |
| SAP system | The address of each SAP Link | 8080/TCP | Sending the data. Each SAP Link has its own address |

With a domain and HTTPS, which Onibex configures as part of an implementation, the traffic goes through port 443.

If you restrict the outbound traffic of the cluster with a firewall or a proxy, the nodes need to reach these image registries:

- Docker Hub and `quay.io`;
- those of the cloud provider: the Amazon ECR of the region and `public.ecr.aws` on AWS, or `mcr.microsoft.com` on Azure.

---

## 5. On the SAP side

- SAP must be able to make outbound HTTP or HTTPS calls to the address of the SAP Link. It is an RFC destination of type G, in transaction `SM59`.
- With internal access, the SAP network must reach the network of the cluster, through a VPN, a peering or the link that applies.
- With HTTPS, import the certificate chain in transaction `STRUST`.
- The SAP transactions and roles needed are in [SAP Transactions and Roles Required for OneConnect](../SAP_Data_Modeler/Data_Modeler_Manuals/16-SAP_Transactions_and_Roles.md).

---

## 6. What Onibex provides

- **Everything needed to install it is public:** the Helm charts and the Terraform code in [oneconnect-deployment](https://github.com/Onibex/oneconnect-deployment), the [source code](../README.md#smart-gateway-source-code) of every component, and this documentation, with the [AWS](./AWS/SmartGateway_Helm_Chart_AWS.md) and [Azure](./Azure/SmartGateway_Helm_Chart_Azure.md) installation guides.
- **The container images** are public on Docker Hub: the installation needs no Docker Hub account or token.
- **Implementation and support**, if you want them: the installation and its verification, the addresses for SAP, and enterprise support. See [Implementation and Support](../README.md#implementation-and-support).

> ⚠️ **Important:** before installing, choose the passwords of the two default accounts of the console, the administrator and the default user. The installation sets them, and they are changed with an upgrade, not in the console. See [Adding New Users](./Using_the_Smart_Gateway/02-Adding_New_Users.md).

---

## 7. Checklist

| # | Item | Value | Owner |
|---|---|---|---|
| 1 | Cloud and region | | |
| 2 | Network range, or the VPC and subnets if you use a VPC of yours | | |
| 3 | Internal or public access | | |
| 4 | Identity with the permissions of section 2 or 3 | | |
| 5 | Quotas confirmed | | |
| 6 | Connectivity between SAP and the cluster | | |
| 7 | Domain and certificate (optional) | | |
| 8 | Contacts for the cloud, the network and SAP | | |
| 9 | Security policies: own KMS key or SCP (if any) | | |
