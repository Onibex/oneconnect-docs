# Install the OneConnect Smart Gateway on AWS (Amazon EKS)

This guide installs the **OneConnect Smart Gateway** in your own AWS account (the BYOC model): an Amazon EKS cluster, Apache Kafka and the Smart Gateway services. It is written for the cloud or platform engineer who runs the installation. Everything it uses is public: the Helm charts and the Terraform code are in the [oneconnect-deployment](https://github.com/Onibex/oneconnect-deployment) repository, and the container images are on Docker Hub, with no account or token needed.

If you would rather have Onibex install it for you, see [Implementation and support](#implementation-and-support).

---

## Overview

| Step | What you do |
|---|---|
| [1. Check the requirements](#1-check-the-requirements) | Decisions, permissions, quotas and tools |
| [2. Create or choose the EKS cluster](#2-create-or-choose-the-eks-cluster) | With the Terraform of the repository, or an EKS cluster you already have |
| [3. Get the charts](#3-get-the-charts) | Clone `oneconnect-deployment` |
| [4. Prepare the secrets](#4-prepare-the-secrets) | The passwords of the database, the services and AKHQ |
| [5. Install Kafka](#5-install-kafka) | The Strimzi operator and the `kafka-platform` chart, or your own Kafka |
| [6. Install OneConnect](#6-install-oneconnect) | The `oneconnect` chart |
| [7. Verify and log in](#7-verify-and-log-in) | Pods, addresses and first use |

With Terraform, the cluster takes about 15 to 20 minutes. The charts take about 20 minutes more with Kafka, or 15 without it.

There are two ways to run Kafka:

| Variant | For whom | What gets installed |
|---|---|---|
| **With Kafka** (default) | You have no Kafka of your own | The Strimzi operator, the `kafka-platform` chart (Kafka, Schema Registry and AKHQ) and the `oneconnect` chart |
| **With your own Kafka** | You already run Kafka, for example Confluent Platform or Confluent Cloud | Only the `oneconnect` chart |

Neither variant installs Kafka Connect up front: the builder service creates one when a workspace needs it.

---

## 1. Check the requirements

- **Read the [Installation Requirements](../Installation_Requirements.md)**: the decisions to make first (region, network range, internal or public access), the AWS permissions and quotas, the network ports and what is needed on the SAP side. For sizing, see [Minimum Requirements](../Minimum_Requirements.md).
- **An IAM identity with administrator permissions**, able to create IAM roles. Whoever creates the cluster with Terraform becomes its administrator. Use the same identity for `kubectl` and Helm, or add an EKS access entry for another one.
- **Tools** on the machine that runs Helm: the AWS CLI, `kubectl`, Helm 3, `git` and `openssl`, in a bash shell (Linux, macOS, or Git Bash on Windows).

---

## 2. Create or choose the EKS cluster

### Option 1: create it with Terraform (recommended)

The repository includes Terraform for AWS in [`terraform/aws`](https://github.com/Onibex/oneconnect-deployment/tree/main/terraform/aws). It creates:

| Resource | Details |
|---|---|
| Network | **A new VPC** (default): 3 availability zones, private subnets for the nodes, public subnets and one NAT gateway. **Or a VPC you already have**: Terraform creates nothing in your network; it checks your VPC and subnets and tags the node subnets |
| Cluster | Amazon EKS, with its own KMS key and a CloudWatch log group |
| Nodes | 2 × `m6a.xlarge` (4 vCPU and 16 GiB each), up to 4, each with an encrypted 100 GiB `gp3` disk |
| For the charts | The `gp3` StorageClass and the AWS Load Balancer Controller |

You can run it from **AWS CloudShell**, with nothing to install on your machine, or from a workstation. Follow the [Terraform README](https://github.com/Onibex/oneconnect-deployment/blob/main/terraform/aws/README.md): the variables, the two `terraform apply` runs and, if your policy does not allow a new VPC, [the option for an existing VPC](https://github.com/Onibex/oneconnect-deployment/blob/main/terraform/aws/README.md#option-b-an-existing-vpc-of-the-customer).

> ⚠️ Keep the Terraform state file (`terraform.tfstate`) in a safe place. Without it, the cluster cannot be changed or deleted with Terraform. It also contains sensitive data.

### Option 2: use an EKS cluster you already have

The charts expect:

- at least 2 nodes with 4 vCPU and 16 GiB each, for example `m6a.xlarge`;
- the EBS CSI driver and a StorageClass named `gp3`. `values-aws.yaml` uses that name for the database, DataSyncHub and Kafka volumes;
- the AWS Load Balancer Controller, which creates the Network Load Balancers of `values-aws.yaml`, and subnets tagged for it: `kubernetes.io/role/internal-elb=1` for internal load balancers and `kubernetes.io/role/elb=1` for public ones;
- outbound internet access from the nodes, usually through a NAT gateway, to pull the container images.

### Connect `kubectl` to the cluster

```bash
aws eks update-kubeconfig --region <region> --name <cluster-name>
kubectl get nodes                                                   # 2 nodes Ready
kubectl get storageclass gp3
kubectl -n kube-system get deployment aws-load-balancer-controller  # 2/2 ready
```

---

## 3. Get the charts

```bash
git clone https://github.com/Onibex/oneconnect-deployment.git
cd oneconnect-deployment
```

Without git, download the repository from GitHub with **Code → Download ZIP** and unzip it.

**Run every command of the next steps from the root folder of the repository.** The charts are in `charts/oneconnect` and `charts/kafka-platform`, version 1.1.1, and the image versions are set in their values.

---

## 4. Prepare the secrets

The charts include no credentials and refuse to install without them. Create these files; git ignores both names. Generate each random value with `openssl rand -hex 32`.

**`charts/oneconnect/secrets.local.yaml`**

```yaml
database:
  rootPassword: "<random>"
  password: "<random>"
appSecrets:
  jwtSecret: "<random, 64 hex characters>"
  softToken: "<random>"
  emailPassword: ""   # optional: SMTP password or API key of the email service
defaultAccounts:
  adminPassword: "<password of administrator@oneconnect.com>"
  defaultUserPassword: "<password of poc@onibex.com>"
```

The two `defaultAccounts` passwords are the ones you log in to the console with, so choose them instead of generating them: 12 to 64 characters, with an uppercase letter, a lowercase letter, a number and a special character, but without `"` or `\`: YAML treats them specially between double quotes, and the saved password would not be the one you type to log in. See [Adding New Users](../Using_the_Smart_Gateway/02-Adding_New_Users.md).

**`charts/kafka-platform/secrets.local.yaml`**, only for the variant with Kafka. It protects AKHQ, the Kafka web UI:

```yaml
akhq:
  security:
    jwtSecret: "<random, at least 32 characters>"
    users:
      - username: admin
        password: "<SHA-256 of the AKHQ admin password>"
        groups: [admin]
```

To get the SHA-256 of the AKHQ admin password (on macOS, use `shasum -a 256` instead of `sha256sum`):

```bash
printf '%s' 'your-akhq-password' | sha256sum
```

- **Keep both files safe, and never commit or share them.** Every `helm upgrade` needs the same values, and the database keeps the passwords it was created with.
- `emailPassword` can stay empty for the installation. The email service needs it to send user activations, password resets and log alerts: see [Configuring the Email Service](../Using_the_Smart_Gateway/01-Configuring_Email_Service_SMTP.md).
- **With your own secret manager**, for example AWS Secrets Manager with External Secrets: create the Kubernetes Secrets yourself and set `database.existingSecret` (keys `root-password`, `database-name`, `username` and `password`) and `appSecrets.existingSecret` (keys `jwt-secret`, `soft-token` and `email-password`) instead of the values above.

---

## 5. Install Kafka

### With Kafka (default)

1. **The Strimzi operator**, which manages Kafka in Kubernetes:

   ```bash
   helm install strimzi-operator strimzi-kafka-operator --repo https://strimzi.io/charts/ \
     --version 0.51.0 -n kafka --create-namespace --wait --timeout 10m
   ```

2. **Kafka, Schema Registry and AKHQ**: Kafka 4.2 in KRaft mode with one broker, Confluent Schema Registry 7.6.0 and AKHQ. Wait until Kafka is `Ready`:

   ```bash
   helm install kafka-platform charts/kafka-platform -n kafka \
     -f charts/kafka-platform/values.yaml \
     -f charts/kafka-platform/values-aws.yaml \
     -f charts/kafka-platform/secrets.local.yaml \
     --wait --timeout 15m
   kubectl wait kafka/kafka-cluster -n kafka --for=condition=Ready --timeout=10m
   ```

   AKHQ gets an internal load balancer. To open it, see [AKHQ](#akhq-the-kafka-web-ui).

### With your own Kafka

Skip Strimzi and `kafka-platform`, and create the `kafka` namespace yourself:

```bash
kubectl create namespace kafka
```

The `oneconnect` chart needs it even without Kafka: it writes there the permissions of the builder, and the builder creates the Kafka Connect of each workspace in it.

The nodes must be able to reach your Kafka and its Schema Registry. Confluent Cloud uses ports 9092 and 443.

---

## 6. Install OneConnect

Choose how the console is reached, as decided in the [Installation Requirements](../Installation_Requirements.md#1-decisions-to-make-first):

- **Public:** run the command as it is. The console and the API gateway get internet-facing Network Load Balancers.
- **Internal:** remove the two `networking.loadBalancer` lines. The load balancers are internal, and the console is reached only from networks connected to the VPC.

```bash
helm install oneconnect charts/oneconnect -n oneconnect --create-namespace \
  -f charts/oneconnect/values-aws.yaml \
  -f charts/oneconnect/secrets.local.yaml \
  --set networking.loadBalancer.type=external \
  --set-string 'networking.loadBalancer.annotations.service\.beta\.kubernetes\.io/aws-load-balancer-scheme=internet-facing' \
  --timeout 20m
```

**With your own Kafka**, add `--set defaultLocalKafka.enabled=false`. Without it, the console offers a "Default Local Kafka" connection that points to a Kafka that does not exist.

- The services take about 5 minutes to become ready: each one waits 300 seconds before its first health check.
- Then a job connects the console to the address of the API gateway and allows that origin in the gateway. Helm returns when the job ends.
- The namespaces `oneconnect`, `kafka` and `datasynchub` are fixed: the services expect them.
- The events may show `FailedToRetrieveImagePullSecret` for `docker-hub-credentials`. It is expected: the pods name that Secret, which is only created to pull with your own Docker Hub account, and Kubernetes pulls the public images without it.

---

## 7. Verify and log in

```bash
kubectl -n oneconnect get pods
kubectl -n oneconnect get svc internal-frontend internal-apigateway
```

| Check | With Kafka | With your own Kafka |
|---|---|---|
| Pods in `oneconnect` | All `Running`, and the jobs `Completed` | The same |
| `kubectl -n kafka get pods` | Kafka, Schema Registry and AKHQ `Running` | No pods |

The `EXTERNAL-IP` of `internal-frontend` is the address of the console. On AWS it is a DNS name that ends in `elb.amazonaws.com`. Open it on port 5050:

```
http://<EXTERNAL-IP of internal-frontend>:5050
```

### First use

1. **Log in** as the administrator, `administrator@oneconnect.com`, with the `defaultAccounts.adminPassword` of your `secrets.local.yaml` (see [Adding New Users](../Using_the_Smart_Gateway/02-Adding_New_Users.md)).
2. **Configure the email service** if you need emails: [Configuring the Email Service](../Using_the_Smart_Gateway/01-Configuring_Email_Service_SMTP.md). Then run the [upgrade](#upgrade) once: it puts the address of the console in the links of the emails.
3. **Create your first SAP Link**, following [Creating SAP Links](../Using_the_Smart_Gateway/03-Creating_a_SAP_Link.md). The administrator creates it for a user, chosen in **Users**:
   - **With Kafka:** choose the default user, `poc@onibex.com`, and its connection **Default Local Kafka**, which belongs to the company of that user. You can also log in as `poc@onibex.com` and create the SAP Link from its own dashboard.
   - **With your own Kafka:** create a connection for Confluent Cloud or Confluent Platform. The Kafka credentials must be allowed to create topics. Confluent Cloud requires 3 replicas: set **Number of replicas** to 3.
4. **Configure SAP** with the address of the SAP Link (an RFC destination of type G in transaction `SM59`). See the SAP side in the [Installation Requirements](../Installation_Requirements.md#5-on-the-sap-side).

### AKHQ, the Kafka web UI

Only with Kafka. AKHQ is internal, so open it through `kubectl`:

```bash
kubectl -n kafka port-forward svc/akhq 18080:8080
```

Then open `http://localhost:18080` and log in as `admin`, with the AKHQ password of [step 4](#4-prepare-the-secrets).

---

## Upgrade

Run `helm upgrade` with the same files and flags as the installation, and add the addresses of the API gateway and of the console:

- without the address of the API gateway, the console goes back to an internal address of the gateway during the upgrade;
- without the address of the console, the links in the emails point to `PENDING`.

```bash
GATEWAY=$(kubectl -n oneconnect get svc internal-apigateway -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
CONSOLE=$(kubectl -n oneconnect get svc internal-frontend -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
helm upgrade oneconnect charts/oneconnect -n oneconnect \
  -f charts/oneconnect/values-aws.yaml \
  -f charts/oneconnect/secrets.local.yaml \
  --set networking.loadBalancer.type=external \
  --set-string 'networking.loadBalancer.annotations.service\.beta\.kubernetes\.io/aws-load-balancer-scheme=internet-facing' \
  --set-string networking.loadBalancer.apigateway.externalIP="$GATEWAY" \
  --set-string networking.loadBalancer.frontend.externalIP="$CONSOLE" \
  --timeout 20m
```

- Keep any other option you used at install, such as `--set defaultLocalKafka.enabled=false`.
- Do not use `--reuse-values` after a release ended as `failed`: Helm would take the values of the last release that succeeded.
- More checks: [Troubleshooting: Upgrades](../../Troubleshooting/02-Deployment_and_Installation.md#8-upgrades).

---

## Uninstall

Uninstall OneConnect before you delete the cluster. Kubernetes creates load balancers and EBS volumes that Terraform does not know about: if they remain, they keep billing, and Terraform cannot delete the VPC.

```bash
helm uninstall oneconnect -n oneconnect --wait --timeout 10m
helm uninstall kafka-platform -n kafka --wait --timeout 10m
helm uninstall strimzi-operator -n kafka --wait --timeout 5m
kubectl delete svc -A --field-selector spec.type=LoadBalancer --wait=true
kubectl delete ns oneconnect kafka datasynchub --ignore-not-found --wait=true
kubectl get pv    # must be empty
```

- With your own Kafka, `kafka-platform` and `strimzi-operator` do not exist: Helm reports it, and nothing else happens.
- `helm uninstall oneconnect` leaves two things, and the two `kubectl delete` commands remove them: the `datasynchub` namespace, which the chart keeps on purpose, and the load balancer that the builder creates for each workspace.
- Deleting the namespaces deletes their volumes, because the `gp3` StorageClass uses the `Delete` reclaim policy.

Then delete the cluster with Terraform, as described in [Destroy](https://github.com/Onibex/oneconnect-deployment/blob/main/terraform/aws/README.md#destroy).

---

## Known limitations

- **The SAP Link address is internal on EKS.** The builder creates the load balancer of each SAP Link, and on EKS it is internal. SAP reaches it through a private connection to the VPC: a VPN, a peering, a Transit Gateway or AWS Direct Connect.
- **AKHQ is internal.** Open it with `kubectl port-forward` ([AKHQ](#akhq-the-kafka-web-ui)).
- **The "Default Local Kafka" connection** is created by the chart for the company of the default user (see [Adding New Users](../Using_the_Smart_Gateway/02-Adding_New_Users.md)):
  - if the last workspace that uses it is deleted, the builder deletes the connection too, and it is back with the next `helm upgrade`;
  - if it is deleted or edited in the console, the next `helm upgrade` creates it again with the values of the chart;
  - if a Secret named `poc-onibex.com-default-local-kafka` was created outside Helm, `helm upgrade` fails with `invalid ownership metadata`. Delete that Secret before the upgrade, and the upgrade creates it again.
- **With your own Kafka there is no AKHQ.** Each time the builder creates a Kafka Connect, it logs `Failed to register Connect in AKHQ config`. It does not affect anything else.
- **The links in the emails** (password reset and user registration) point to `PENDING` until you run the [upgrade](#upgrade) with the address of the console. The link of the registration email starts with `https`: open it with `http`.
- **Docker Hub limits the pulls without an account** per public IP address ([Docker Hub usage and limits](https://docs.docker.com/docker-hub/usage/)). If many nodes share one public IP, or after several reinstallations in a row, pods can show `toomanyrequests`. Wait and retry, or pull with your own Docker Hub account: add `dockerHub.createSecret: true`, `dockerHub.username` and `dockerHub.token` to `charts/oneconnect/secrets.local.yaml` and run the [upgrade](#upgrade). See [Troubleshooting: image pulls](../../Troubleshooting/02-Deployment_and_Installation.md#2-imagepullbackoff--errimagepull).

For other problems, see [Troubleshooting: Deployment and Installation](../../Troubleshooting/02-Deployment_and_Installation.md).

---

## Google Cloud (GKE)

The charts also include `values-gcp.yaml` for Google Kubernetes Engine. A dedicated guide is not published yet. For an installation on GKE, contact us at [contact@onibex.com](mailto:contact@onibex.com).

---

## Implementation and support

**Go to production with the team that builds OneConnect.** Onibex provides implementation services and enterprise support. [Talk to an expert](mailto:contact@onibex.com).
