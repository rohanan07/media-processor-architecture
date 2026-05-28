# media-processor-architecture
# Cloud-Native Event-Driven Media Processor

A production-ready, highly-available, and completely automated media processing platform built on AWS using a serverless Kubernetes (EKS Fargate) orchestration plane, managed entirely via Infrastructure as Code (IaC) and GitOps pipelines.

## 🔗 Repository Components

| Component | Description | Tech Stack | Link |
| :--- | :--- | :--- | :--- |
| 🏗️ **Infrastructure** | Core cloud network and Kubernetes control plane declaration | Terraform, AWS VPC, EKS, IAM | [View Repo ↗](https://github.com/rohanan07/media-processor-infra) |
| 💻 **Application Code** | REST API Layer & background asynchronous worker processing microservices | Node.js, Express, Docker | [View Repo ↗](https://github.com/rohanan07/media-processor-apps) |
| 🔄 **GitOps Manifests** | Declarative environment tracking configurations and deployment blueprints | ArgoCD, KEDA, Kustomize | [View Repo ↗](https://github.com/rohanan07/media-processor-gitops) |

---

## 📐 System Architecture & Data Flow

The platform handles continuous data ingestion and automated resource lifecycle execution through a clean decoupled layout:

1. **Ingestion:** Users submit multi-part media workloads through a Node.js REST API exposed via an internal service abstraction.
2. **Storage:** The API securely signs payloads and offloads raw objects to an isolated Amazon S3 bucket, creating a persistent transactional record inside Amazon DynamoDB.
3. **Queueing:** Concurrently, an orchestration payload event is published to an internal clustered Redis deployment queue.
4. **Autoscaling:** A KEDA (Kubernetes Event-driven Autoscaling) operator queries the queue dimensions and dynamically flags EKS to scale serverless worker pods up from `0` to handle spike traffic.
5. **Observability:** Custom cluster behaviors, scrapers, and queue processing durations are managed by a Prometheus operator and projected natively via live Grafana dash layouts.

---

## 🚀 Key Architectural Implementations

### 1. Zero-Trust Cloud Identity (IRSA)
To eliminate static, hardcoded AWS Access Keys (`AWS_ACCESS_KEY_ID`), security authorization boundaries utilize EKS OpenID Connect (OIDC) identities. Pod service accounts are annotated with fine-grained AWS IAM roles (`AssumeRoleWithWebIdentity`), allowing temporary token injection natively at the runtime environment layer.

### 2. Declaration-Driven GitOps Configuration Management
Continuous Delivery is fully delegated to ArgoCD utilizing an App-of-Apps architectural design pattern. Environment layers (`environments/dev`) utilize Kustomize to seamlessly overlay parameter variations, cluster addresses, and target imagery references without modifying core architectural codebase blueprints.

### 3. Serverless Cluster Economy
Compute operations run strictly within serverless AWS Fargate resource pools across dedicated private subnets. Utilizing KEDA message-depth metrics to drive horizontal resource adjustments ensures that background workers scale completely back down to `0` instances when workloads clear, achieving maximum infrastructure cost optimization.
