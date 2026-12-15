Here is a clear, structured guide covering these 12 core Amazon EKS interview questions, designed so you can explain both the underlying architecture and practical production usage smoothly to an interviewer.

1. What is Amazon EKS and how does it work?

How to explain it:
Amazon Elastic Kubernetes Service (EKS) is a managed Kubernetes service where AWS operates, scales, and maintains the Kubernetes control plane across multiple Availability Zones so you don't have to manage master nodes or etcd.
• How it works under the hood:
	1. Control Plane (AWS-Managed VPC): When you provision an EKS cluster, AWS creates dedicated, single-tenant instances running the Kubernetes API server, etcd database, scheduler, and controller manager across at least three AZs. AWS automatically replaces unhealthy control plane instances, scales them as cluster load grows, and handles encrypted etcd backups.
	2. Data Plane (Customer VPC): You connect worker nodes—either EC2 instances (Managed Node Groups, Self-Managed Nodes, or Karpenter-provisioned nodes) or serverless containers (AWS Fargate)—inside your own VPC.
	3. Communication: Worker nodes run kubelet and kube-proxy, communicating securely with the EKS API server over TLS via the cluster endpoint.

2. What is the difference between EKS and self-managed Kubernetes?

How to explain it:
The main difference comes down to who owns control plane availability, etcd maintenance, and AWS cloud integrations.

Dimension	Amazon EKS	Self-Managed Kubernetes (e.g., kubeadm on EC2)
Control Plane HA	Managed by AWS across 3 AZs with a 99.95% SLA.	You build and maintain multi-master HA, load balancers, and failover manually.
etcd Operations	Automated replication, disk IOPS tuning, encryption, and snapshots by AWS.	You manage etcd quorum, defragmentation, storage performance, and backups.
Security & Patching	AWS applies Kubernetes and OS security patches to the control plane automatically.	You manually patch master node OS packages and Kubernetes control plane binaries.
AWS Ecosystem	Native integration with IAM, VPC CNI, ALB/NLB, CloudWatch, and GuardDuty.	Requires installing and maintaining third-party cloud controller managers and auth plugins.
Cost Structure	Fixed ~$0.10/hour (~$73/month) cluster fee + worker node compute costs.	No cluster management fee, though you pay for the EC2 instances running your master nodes.


3. How do you create and manage EKS clusters?

How to explain it:
While you can click through the AWS Console for quick demos, in production we manage EKS declaratively using Infrastructure as Code so clusters are repeatable and auditable:
1. Terraform / OpenTofu (Industry Standard): Using the terraform-aws-modules/eks/aws module (or AWS CDK) to provision the VPC, private/public subnets, IAM roles, KMS encryption keys, EKS control plane, and node groups in version-controlled code.
2. eksctl: The official CLI tool for EKS. It lets you spin up clusters, enable OIDC providers, and configure add-ons using clean YAML files.
3. Day-2 Management: Once running, we manage core add-ons (vpc-cni, CoreDNS, kube-proxy) via EKS Managed Add-ons and deploy workloads using kubectl, Helm, and GitOps controllers like ArgoCD.

4. What are managed node groups in EKS?

How to explain it:
EKS Managed Node Groups automate the provisioning and lifecycle management of EC2 worker nodes for your cluster.
• How they work & key benefits:
	• Behind the scenes, AWS creates and manages an EC2 Auto Scaling Group (ASG) using EKS-optimized AMIs (Amazon Linux 2023 or Bottlerocket).
	• Graceful Rolling Upgrades: When you upgrade the Kubernetes version or AMI, EKS automatically cordons old nodes, drains pods gracefully while respecting PodDisruptionBudgets (PDBs), launches updated nodes, and terminates old ones—avoiding application downtime.
	• Customization: You can mix On-Demand and Spot instances, attach custom EC2 Launch Templates (for custom disk sizes, security groups, or bootstrap scripts), and apply Kubernetes labels and taints natively.

5. How does EKS integrate with IAM?

How to explain it:
EKS uses AWS IAM for authentication (verifying who you are) and Kubernetes RBAC for authorization (defining what you can do inside the cluster):
1. Authentication Flow: When a user or CI/CD pipeline runs a kubectl command, the AWS CLI invokes aws eks get-token to generate a short-lived, cryptographically signed bearer token. The EKS API server passes this token to AWS IAM to verify the caller's identity.
2. Authorization via EKS Access Entries:
	• Historically, EKS mapped IAM roles to Kubernetes RBAC groups via a ConfigMap named aws-auth, where a syntax mistake could lock admins out of the cluster.
	• Today, we use EKS Cluster Access Entries—an AWS API that directly maps IAM users or roles to built-in Amazon EKS Access Policies (like AmazonEKSClusterAdminPolicy) or custom Kubernetes RBAC groups safely.
3. Pod-Level Permissions: Pods authenticate to AWS services using EKS Pod Identity or IRSA.

6. What is IAM Roles for Service Accounts (IRSA)?

How to explain it:
IRSA lets you bind an AWS IAM role directly to a Kubernetes ServiceAccount, granting fine-grained AWS permissions at the Pod level (for example, letting only the payment pod access a specific DynamoDB table) rather than attaching broad permissions to the EC2 worker node.
• How it works step-by-step:
	1. You associate an OpenID Connect (OIDC) identity provider with your EKS cluster.
	2. You create an IAM role whose trust policy trusts the cluster's OIDC provider and restricts usage to a specific namespace and ServiceAccount (system:serviceaccount:prod:payment-sa).
	3. You annotate the Kubernetes ServiceAccount with the IAM Role ARN (https://amazonaws.com).
	4. When a pod uses that ServiceAccount, EKS injects an OIDC token file and environment variables (AWS_ROLE_ARN, AWS_WEB_IDENTITY_TOKEN_FILE). The AWS SDK inside the container automatically exchanges this token via sts:AssumeRoleWithWebIdentity for temporary AWS credentials.
• (Bonus interview detail: Mention EKS Pod Identity, AWS's newer alternative that removes the per-cluster OIDC setup and lets you reuse a single IAM role across multiple EKS clusters.)

7. How do you secure Amazon EKS clusters?

How to explain it:
I secure EKS using a defense-in-depth approach across network, identity, data, and runtime layers:
1. Network Isolation: Place all worker nodes in private subnets with no public IPs. Restrict the EKS API server endpoint to Private (or Public+Private with strict corporate VPN CIDR allowlists).
2. Identity & Least Privilege: Use EKS Access Entries for user/CI access, IRSA or EKS Pod Identity for pod AWS permissions, and enforce IMDSv2 (hop limit = 1) on EC2 nodes so containers cannot query the node's IAM instance profile.
3. Secrets & Encryption: Enable AWS KMS envelope encryption for Kubernetes Secrets stored in etcd, encrypt EBS volumes at rest, and pull sensitive credentials dynamically from AWS Secrets Manager.
4. Pod & Traffic Controls: Enforce Kubernetes Pod Security Standards (PSS) (blocking privileged containers or running as root) and apply NetworkPolicies (using Amazon VPC CNI native support or Cilium) to restrict pod-to-pod traffic.
5. Image & Runtime Security: Scan container images in Amazon ECR for vulnerabilities, deploy only immutable image tags, and enable Amazon GuardDuty Runtime Monitoring for EKS.

8. How do you manage networking in EKS using VPC and CNI?

How to explain it:
By default, EKS uses the Amazon VPC CNI (aws-node) plugin, which integrates Kubernetes pod networking directly with your AWS VPC.
• How it works:
	• Instead of creating an overlay network (like VXLAN), the VPC CNI attaches Elastic Network Interfaces (ENIs) to each EC2 worker node and pre-allocates real secondary private IP addresses from your VPC subnet to every pod.
	• Because pods use native VPC IPs, traffic routes at near-native VPC speed without encapsulation overhead, VPC Flow Logs work natively, and you can attach AWS Security Groups directly to Pods.
• Preventing IP Exhaustion (Key production topic):
	• EC2 instances have strict limits on ENIs and IPs per ENI, and small subnets (like /24) can run out of IPs quickly.
	• To solve this, we enable IP Prefix Delegation (ENABLE_PREFIX_DELEGATION=true), which assigns /28 CIDR blocks (16 IPs per slot) to ENIs, or configure Custom Networking to place pods in a dedicated secondary VPC CIDR range (such as 100.64.0.0/16).

9. What is the role of kube-proxy in EKS?

How to explain it:
kube-proxy runs as a DaemonSet on every worker node and implements the networking abstraction behind Kubernetes Service resources.
• What it actually does:
	• Pods are ephemeral and their IP addresses change every time they restart or scale, so a Kubernetes Service provides a single, stable virtual IP (ClusterIP).
	• kube-proxy continuously watches the EKS API server for changes to Services and EndpointSlices and programs packet-forwarding rules (iptables or IPVS on Linux nodes) directly into the host kernel.
	• When traffic hits a Service's ClusterIP or NodePort, kube-proxy's kernel rules intercept the packets and load-balance them directly to the IP addresses of the healthy backing pods.

10. How do you deploy applications to EKS?

How to explain it:
Deploying an application to EKS involves defining the workload, packaging manifests for repeatable environments, and exposing traffic:
1. Workload Definitions: Create declarative manifests (Deployment for stateless apps, StatefulSet for stateful apps) referencing container images in Amazon ECR, CPU/memory requests and limits, readiness/liveness probes, and a ClusterIP Service.
2. Packaging (Helm or Kustomize): Use Helm charts for parameterized deployments and third-party tools, or Kustomize to layer environment-specific overrides (dev, staging, prod) over clean base YAML manifests.
3. Exposing Traffic: Install the AWS Load Balancer Controller. Creating an HTTP/HTTPS Ingress automatically provisions an AWS Application Load Balancer (ALB), while creating a Service (type: LoadBalancer) provisions an AWS Network Load Balancer (NLB). In production, we run the controller in ip target mode so the load balancer sends traffic straight to pod IPs.

11. How do you implement autoscaling in EKS?

How to explain it:
Effective autoscaling in EKS operates at two layers—Pod-level and Node-level:
1. Horizontal Pod Autoscaler (HPA): Scales the number of pod replicas up or down based on CPU, memory, or custom metrics (like HTTP requests per second) gathered by the Metrics Server or Prometheus.
2. KEDA (Kubernetes Event-driven Autoscaling): Scales pods based on external event sources such as AWS SQS queue depth, Kafka consumer lag, or scheduled cron windows—including scaling deployments down to zero when idle.
3. Vertical Pod Autoscaler (VPA): Analyzes historical CPU/memory usage and adjusts or recommends right-sized resource requests for containers.
4. Node-Level Autoscaling (Karpenter or Cluster Autoscaler): Whenever HPA/KEDA creates more pods than current nodes can schedule, the node autoscaler automatically provisions new EC2 instances.

12. What is Cluster Autoscaler in EKS?

How to explain it:
Cluster Autoscaler (CA) is a Kubernetes controller that automatically adjusts the desired size of EC2 Auto Scaling Groups (ASGs) attached to your EKS cluster.
• How it works:
	• Scale Up: Every 10 seconds, CA checks for pods stuck in a Pending state due to insufficient CPU, memory, or GPU resources. If adding a node from an existing ASG satisfies the pod's scheduling constraints, CA increases that ASG's DesiredCapacity.
	• Scale Down: When a node's resource utilization drops below a threshold (default 50%) for 10 minutes and all of its pods can safely move to other nodes, CA cordons the node, drains the pods, and terminates the EC2 instance.
• (Interview Tip: Mention that Karpenter is now the preferred modern alternative in EKS because it calls the EC2 Fleet API directly without pre-configured ASGs, provisions right-sized nodes in seconds, and actively consolidates fragmented workloads to save costs.)


Here are detailed, interview-ready answers for questions 13 through 20, structured so you can clearly explain both the architectural reasoning and practical execution to an interviewer.

13. How do you monitor EKS clusters using CloudWatch and Prometheus?

How to explain it:
In production, we combine AWS CloudWatch (for control plane logs and AWS infrastructure visibility) with Prometheus and Grafana (for granular, real-time Kubernetes and application metrics):
• Amazon CloudWatch:
	• Control Plane Logging: Enable API server, Audit, Authenticator, Controller Manager, and Scheduler logs in the EKS cluster settings so control plane events stream directly to CloudWatch Logs for security auditing and debugging.
	• Container Insights & Fluent Bit: Deploy the CloudWatch Observability add-on (or Fluent Bit DaemonSet) to ship container stdout/stderr logs to CloudWatch Logs and collect node, pod, and namespace CPU, memory, disk, and network metrics into CloudWatch Metrics.
• Prometheus & Grafana:
	• Deploy the kube-prometheus-stack (or Amazon Managed Service for Prometheus (AMP) so you don't manage Prometheus storage) to scrape /metrics endpoints from kube-state-metrics, cAdvisor, node-exporter, and custom application endpoints.
	• Visualize cluster health in Grafana dashboards and route alerts through Alertmanager to Slack or PagerDuty for events like frequent pod restarts, high API latency, or node disk pressure.

14. How do you troubleshoot failed Pods in EKS?

How to explain it:
I follow a structured diagnostic workflow depending on the pod's failure state:
1. Always Start with Events: Run kubectl describe pod <pod-name> -n <namespace> and inspect the Events table at the bottom—most scheduling, volume, and image issues appear right there.
2. Pod Stuck in Pending (Scheduling failure):
	• Insufficient CPU/Memory: Worker nodes are full and the autoscaler hasn't provisioned capacity yet (or hit an AWS EC2 vCPU quota limit).
	• VPC IP Exhaustion: Events show FailedCreatePodSandBox or failed to assign an IP address to container.
	• Constraints/Storage: Check node taints/tolerations, nodeSelector, or an unbound PersistentVolumeClaim.
3. Pod in CrashLoopBackOff / Error (Container crash):
	• Run kubectl logs <pod-name> --previous to inspect logs from the container right before it terminated.
	• Check exit codes: Exit Code 137 (OOMKilled) means the container hit its memory limit; Exit Code 1 points to an application error, missing ConfigMap/Secret, or failed database connection.
	• Verify livenessProbe delays—an aggressive probe can kill a slow-starting JVM/Node app before initialization finishes.
4. Pod in ImagePullBackOff: Confirm the ECR image tag exists, verify the node IAM role has ecr:BatchGetImage permissions, or check private subnet NAT Gateway / ECR VPC Endpoint connectivity.

15. How do you handle upgrades in Amazon EKS?

How to explain it:
EKS upgrades must be executed one minor version at a time (e.g., 1.31 → 1.32) in a strict sequence to prevent downtime:
1. Pre-Upgrade Checks: Review EKS Upgrade Insights in the AWS Console and run tools like pluto or kubent against your manifests and Helm charts to catch deprecated Kubernetes APIs before starting.
2. Upgrade the Control Plane: Initiate the control plane upgrade via Terraform or CLI (~10–15 minutes). Running pods and traffic continue uninterrupted during this step.
3. Upgrade Core Add-ons & Controllers: Upgrade vpc-cni, CoreDNS, kube-proxy, the AWS Load Balancer Controller, and EBS/EFS CSI drivers to versions compatible with the new Kubernetes release.
4. Upgrade Worker Nodes (Data Plane): Perform a rolling update on Managed Node Groups (or trigger drift replacement in Karpenter). Always configure PodDisruptionBudgets (PDBs) on critical services so EKS never drains all replicas of an application simultaneously.

16. How do you implement blue-green deployment in EKS?

How to explain it:
Blue-Green deployment eliminates release downtime and provides instant rollback by running two identical environments—Blue (current live version) and Green (new candidate version)—in parallel:
• Approach 1: AWS Load Balancer Controller (ALB Target Group Weighting):
	1. Deploy app-blue and app-green as separate Kubernetes Deployments and Services.
	2. Configure an ALB Ingress using weighted target group routing (blue: 100, green: 0).
	3. Validate app-green using internal smoke tests or a header/host routing rule. Once verified, shift traffic weights to blue: 0, green: 100. If issues appear, flip weights back to Blue immediately.
• Approach 2: Argo Rollouts (Automated Progressive Delivery):
	• Replace standard Deployment manifests with an Argo Rollout resource using strategy: blueGreen. Argo Rollouts automatically creates a previewService for testing the Green pods and atomically switches the activeService selector once automated health checks or manual approval passes.

17. How do you manage secrets securely in EKS?

How to explain it:
Native Kubernetes Secrets are only base64-encoded by default and should never be committed to Git. In production, we use a three-layer approach:
1. External Secrets Operator (ESO) — Most Common Pattern: ESO runs inside EKS, authenticates to AWS Secrets Manager or SSM Parameter Store via IRSA or EKS Pod Identity, and automatically syncs secrets into native Kubernetes Secret objects—including automatic rotation when credentials update in AWS.
2. Secrets Store CSI Driver (ASCP): For stricter compliance, mounts secrets from AWS Secrets Manager directly into pods as in-memory ephemeral files (tmpfs) so secrets never touch etcd.
3. KMS Envelope Encryption: Enable AWS KMS encryption at the EKS cluster level so any native Kubernetes Secret stored in etcd is encrypted at rest.

18. How do you integrate EKS with CI/CD pipelines?

How to explain it:
The modern standard for EKS CI/CD separates Continuous Integration (CI) from Continuous Deployment (CD) using GitOps:
1. CI Stage (GitHub Actions, GitLab CI, Jenkins, or CodeBuild):
	• Runs unit tests, linting, and container vulnerability scans on code changes.
	• Builds the Docker image, tags it with an immutable Git commit SHA (never latest), and pushes it to Amazon ECR—authenticating via OIDC rather than long-lived AWS access keys.
	• Commits the updated image tag into a separate Kubernetes configuration/Helm Git repository.
2. CD Stage (ArgoCD or Flux):
	• ArgoCD runs inside the EKS cluster, continuously watching the configuration Git repository.
	• When it detects a diff between Git and the cluster, it reconciles the desired state into EKS—keeping the EKS API endpoint completely private while providing full audit logs and one-click Git rollbacks.

19. What are common Amazon EKS production issues and fixes?

How to explain it:
Here are four high-impact production issues and how to fix them:
1. VPC Subnet IP Exhaustion (FailedCreatePodSandBox):
	• Cause: Pods consume real VPC IPs, quickly draining small /24 subnets during traffic spikes.
	• Fix: Enable VPC CNI Prefix Delegation (ENABLE_PREFIX_DELEGATION=true) or configure Custom Networking with secondary VPC CIDR blocks (100.64.0.0/16).
2. 502 Bad Gateway Errors During Rolling Deployments:
	• Cause: Kubernetes terminates a pod before the ALB finishes deregistering its IP from the target group, or routes traffic to a new pod before it is ready.
	• Fix: Run the AWS Load Balancer Controller in ip mode with Pod Readiness Gates, and add a lifecycle.preStop hook (sleep 10) on containers so active connections drain cleanly before SIGTERM.
3. Intermittent DNS Timeouts (CoreDNS Throttling):
	• Cause: Linux's default ndots:5 setting causes external domain lookups to trigger up to 5 internal search queries, overwhelming CoreDNS pods.
	• Fix: Deploy NodeLocal DNSCache as a DaemonSet on every worker node, scale CoreDNS replicas horizontally, and tune ndots:2 in pod dnsConfig.
4. Containers Getting OOMKilled or CPU-Throttled:
	• Cause: Under-sized memory limits trigger kernel OOM kills (Exit Code 137), while tight CPU limits cause Linux CFS throttling even when node CPU is idle.
	• Fix: Set memory requests == limits for predictable scheduling, and set accurate CPU requests without overly restrictive CPU limits unless strict multi-tenant capping is required.

20. What are best practices for Amazon EKS in production?

How to explain it:
If I were designing a production-ready EKS platform from scratch, I would enforce these standards:
• High Availability: Span worker nodes across at least 3 Availability Zones, define PodDisruptionBudgets (PDBs) for all critical workloads, and use Pod Topology Spread Constraints so replicas distribute evenly across nodes and AZs.
• Right-Sized Compute: Use Karpenter with On-Demand instances for stateful/baseline workloads and Spot instances for stateless microservices, running on Bottlerocket OS for faster boot times and a minimal security footprint.
• Traffic Routing: Run the AWS Load Balancer Controller in ip target mode so ALBs/NLBs route traffic directly to pod IPs without an extra NodePort hop.
• Resource Governance: Enforce LimitRanges and ResourceQuotas per namespace so one misbehaving service cannot starve the cluster.
• Lifecycle & Automation: Manage 100% of infrastructure with Terraform, deploy applications via GitOps (ArgoCD), use immutable image tags, and upgrade Kubernetes minor versions regularly so you stay within AWS Standard Support and avoid costly Extended Support charges.

