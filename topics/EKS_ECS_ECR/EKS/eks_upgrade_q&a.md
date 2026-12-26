AWS EKS Upgrade: 25 Most Asked DevOps Interview Questions with Detailed Answers

These questions cover AWS EKS upgrades in real production environments, especially when clusters are managed using Terraform.

I've organized them into three levels:

Basic: Questions 1–8
Intermediate: Questions 9–17
Advanced and scenario-based: Questions 18–25

The answers are written so you can explain them directly to an interviewer.

PART 1: Basic EKS Upgrade Interview Questions
Q1. How do you upgrade an AWS EKS cluster in production?

Answer:

In production, we follow a phased upgrade process rather than upgrading all components simultaneously.

Step 1: Pre-upgrade validation

We check:

Current Kubernetes version.
Target Kubernetes version compatibility.
Cluster and node health.
Deprecated Kubernetes APIs.
EKS add-on compatibility.
PodDisruptionBudgets.
Application replicas.
Available worker-node capacity.
Backup and recovery readiness.

Step 2: Upgrade lower environments

First, we upgrade development and staging clusters and perform application testing.

Step 3: Upgrade the control plane

If Terraform manages EKS, we update the Kubernetes version.

resource "aws_eks_cluster" "production" {
  name    = "production-eks"
  role_arn = var.cluster_role_arn
  version = "1.33"

  vpc_config {
    subnet_ids = var.private_subnet_ids
  }
}


Execute:

terraform plan
terraform apply


Step 4: Upgrade add-ons and worker nodes

We update add-ons according to their compatibility requirements and upgrade managed node groups using a rolling strategy.

Step 5: Post-upgrade validation

We verify application health, node readiness, networking, and monitoring.

Interview summary:

We perform EKS upgrades in stages: pre-upgrade validation, lower-environment testing, control-plane upgrade, compatible add-on upgrades, worker-node rolling upgrades, and post-upgrade application validation.

Q2. What is the difference between an EKS control-plane upgrade and a worker-node upgrade?

Answer:

An EKS cluster has two major components.

1. Control plane

The control plane manages Kubernetes operations such as:

API requests.
Scheduling.
Cluster state.
Controller operations.

AWS manages the EKS control-plane infrastructure.

2. Worker nodes

Worker nodes are the machines where application Pods run.

They can be EC2 instances managed through EKS managed node groups, self-managed nodes, or other supported compute options.

During a control-plane upgrade, AWS updates the managed Kubernetes control-plane infrastructure.

During a worker-node upgrade, nodes are replaced or updated, which can require application Pods to be rescheduled.

Important difference:

A control-plane upgrade normally does not require restarting existing application Pods.

A worker-node upgrade can disrupt Pods unless availability is properly configured.

Interview summary:

AWS manages the control-plane upgrade process, but DevOps engineers are responsible for initiating the upgrade and managing worker-node and workload compatibility.

Q3. Can we upgrade EKS directly from Kubernetes 1.30 to 1.33?

Answer:

No. For an in-place EKS upgrade, the control plane must be upgraded one Kubernetes minor version at a time.

For example:

Upgrade 1.30 to 1.31.
Validate the cluster.
Upgrade 1.31 to 1.32.
Validate again.
Upgrade 1.32 to 1.33.

At each stage, we must ensure worker nodes and add-ons remain compatible.

Interview summary:

EKS control-plane upgrades are performed sequentially, one minor version at a time. We validate cluster health and component compatibility between upgrades.

Q4. Does upgrading the EKS control plane cause application downtime?

Answer:

Normally, an EKS control-plane upgrade does not directly stop running application Pods.

AWS manages the highly available control-plane infrastructure.

Existing worker nodes continue running application containers.

However, there are still potential risks:

Deprecated APIs.
Incompatible controllers.
Admission webhook failures.
Add-on incompatibilities.
Kubernetes API connectivity interruptions.

Therefore, we validate the application before and after the upgrade.

Interview summary:

A control-plane upgrade is designed to preserve running workloads, but application availability must still be verified because cluster integrations and controllers may be affected.

Q5. What are the prerequisites for an EKS upgrade?

Answer:

Before upgrading production EKS, we verify the following.

Cluster health

kubectl get nodes
kubectl get pods -A
kubectl get deployments -A


Current Kubernetes version

aws eks describe-cluster \
  --name production-eks \
  --query "cluster.version"


Node-group versions

aws eks list-nodegroups \
  --cluster-name production-eks


EKS upgrade insights

aws eks list-insights \
  --cluster-name production-eks


PodDisruptionBudgets

kubectl get pdb -A


We also review:

Add-on compatibility.
Deprecated APIs.
Available subnet IP addresses.
EC2 capacity and quotas.
Application backups.
Monitoring dashboards.
Rollback or recovery strategy.

Interview summary:

The most important prerequisites are healthy workloads, compatible Kubernetes APIs and add-ons, sufficient capacity, properly configured PDBs, and tested recovery procedures.

Q6. Why do we need PodDisruptionBudgets during an EKS upgrade?

Answer:

During worker-node upgrades, EKS attempts to drain Pods from old nodes.

A PodDisruptionBudget limits how many matching Pods can be voluntarily disrupted simultaneously.

Suppose our payment application has three replicas.

apiVersion: policy/v1
kind: PodDisruptionBudget

metadata:
  name: payment-pdb

spec:
  minAvailable: 2

  selector:
    matchLabels:
      app: payment


This configuration requires at least two healthy payment Pods during voluntary disruptions.

If all three Pods are healthy, Kubernetes can normally permit one disruption.

If only two are healthy, another eviction may be blocked.

Important: A PDB does not guarantee zero downtime. It also does not prevent every kind of failure.

Interview summary:

We use PDBs to protect application availability during voluntary node disruptions. They help prevent too many application Pods from being evicted simultaneously.

Q7. What is the purpose of max_unavailable in an EKS node group?

Answer:

The max_unavailable setting controls how many worker nodes can be unavailable during a managed node-group update.

Example:

resource "aws_eks_node_group" "workers" {

  cluster_name = aws_eks_cluster.production.name

  node_group_name = "production-workers"

  node_role_arn = var.node_role_arn

  subnet_ids = var.private_subnet_ids

  version = "1.33"

  scaling_config {
    desired_size = 3
    min_size     = 3
    max_size     = 6
  }

  update_config {
    max_unavailable = 1
  }
}


Here:

max_unavailable = 1


means EKS limits the number of unavailable nodes during the managed update.

This helps reduce the number of nodes affected at once.

However, application availability also depends on replica counts, PDBs, and replacement capacity.

Interview summary:

We generally configure a conservative max_unavailable value during production node upgrades to limit simultaneous node disruption.

Q8. What happens internally during an EKS managed node-group upgrade?

Answer:

The managed node-group update involves several stages.

EKS prepares replacement node capacity.
New nodes join the Kubernetes cluster.
EKS prepares old nodes for draining.
Kubernetes checks whether Pods can be evicted.
Application Pods are rescheduled.
Old nodes are terminated.
EKS continues until the node group reaches the desired version.

Suppose we have:

Node 1: Kubernetes 1.32
Node 2: Kubernetes 1.32
Node 3: Kubernetes 1.32


After the upgrade:

Node 4: Kubernetes 1.33
Node 5: Kubernetes 1.33
Node 6: Kubernetes 1.33


The exact order of replacement depends on the managed update process.

Interview summary:

EKS managed node groups automate worker-node replacement and draining. Kubernetes reschedules application Pods, while PDBs and available capacity help preserve application availability.

PART 2: Intermediate EKS Upgrade Questions
Q9. How do you upgrade EKS using Terraform without upgrading control plane and nodes together?

Answer:

We maintain separate version variables.

variable "control_plane_version" {
  type = string
}

variable "node_group_version" {
  type = string
}


Initially:

control_plane_version = "1.32"
node_group_version    = "1.32"


For the control-plane upgrade:

control_plane_version = "1.33"
node_group_version    = "1.32"


Run:

terraform plan
terraform apply


Validate the control plane.

Then change:

control_plane_version = "1.33"
node_group_version    = "1.33"


Apply the node-group update separately.

This allows us to validate each stage.

Interview summary:

We use separate Terraform variables or independently managed modules for control-plane and worker-node versions so that upgrades can be executed and validated in controlled stages.

Q10. What happens if Terraform shows that the EKS cluster will be replaced?

Answer:

We should stop the deployment immediately.

A production Kubernetes version upgrade should not unexpectedly destroy and recreate the existing cluster.

For example, if Terraform shows:

-/+ aws_eks_cluster.production


it indicates replacement.

We investigate:

Changes to immutable resource attributes.
Terraform provider upgrades.
Module changes.
Terraform state issues.
Configuration drift.

We review:

terraform plan


And:

terraform state show aws_eks_cluster.production


We do not approve the change until we understand why Terraform proposes replacement.

Interview summary:

In production, we never blindly apply Terraform changes. If the plan proposes replacing an existing EKS cluster, we stop and investigate before proceeding.

Q11. Why should EKS add-ons be upgraded?

Answer:

EKS add-ons provide important cluster functionality.

For example:

Amazon VPC CNI

Provides Pod networking.

CoreDNS

Provides DNS resolution inside Kubernetes.

kube-proxy

Supports Kubernetes Service networking.

EBS CSI driver

Provides integration with Amazon EBS volumes.

When upgrading Kubernetes, existing add-on versions may not be compatible with the target release.

Therefore, we check supported versions.

aws eks describe-addon-versions \
  --addon-name vpc-cni \
  --kubernetes-version 1.33


We select a compatible version and update it using Terraform or the approved deployment mechanism.

Interview summary:

Add-on compatibility is essential because networking, DNS, and storage integrations must continue functioning after the Kubernetes upgrade.

Q12. What happens if CoreDNS is not compatible with the upgraded cluster?

Answer:

CoreDNS provides DNS resolution for Kubernetes workloads.

If CoreDNS becomes unhealthy or incompatible, applications may experience DNS resolution failures.

For example, an application may fail to resolve the internal hostname of another Kubernetes Service.

We troubleshoot using:

kubectl get pods -n kube-system

kubectl logs -n kube-system \
  deployment/coredns

kubectl describe deployment coredns \
  -n kube-system


We also verify:

CoreDNS add-on health.
Compatible CoreDNS version.
Available CoreDNS replicas.
Node capacity.
DNS configuration.

Interview summary:

CoreDNS must remain healthy during an EKS upgrade because DNS failures can interrupt communication between applications even when their Pods are running.

Q13. What happens if a PodDisruptionBudget blocks a node upgrade?

Answer:

Suppose an application has two replicas.

Its PDB is configured as:

minAvailable: 2


Both Pods must remain available.

If EKS tries to drain a node containing one of these Pods, Kubernetes may reject the eviction because it would violate the PDB.

The node upgrade can become blocked or fail.

We investigate:

kubectl get pdb -A

kubectl describe pdb payment-pdb

kubectl get pods -o wide


Possible solutions include:

Increasing application replicas.
Providing additional worker-node capacity.
Fixing unhealthy Pods.
Correcting scheduling constraints.
Reviewing whether the PDB is appropriate.

We avoid forcing node termination because that may cause downtime.

Interview summary:

If a PDB blocks an upgrade, we fix application availability or scheduling constraints rather than immediately forcing the node upgrade.

Q14. How do you monitor an EKS upgrade?

Answer:

We monitor both infrastructure and application health.

Infrastructure checks

kubectl get nodes -w

kubectl get pods -A -o wide

kubectl get events -A \
  --sort-by=.lastTimestamp


EKS control-plane status

aws eks describe-cluster \
  --name production-eks \
  --query "cluster.status"


Application checks

kubectl get deployments -A

kubectl get pdb -A


Monitoring tools

We use tools such as:

Amazon CloudWatch.
Prometheus.
Grafana.
Application performance monitoring.
AWS Load Balancer metrics.

Important metrics include:

HTTP 5xx errors.
Application response latency.
Healthy load-balancer targets.
Pod restart counts.
Pending Pods.
Node readiness.
CPU and memory utilization.

Interview summary:

During an EKS upgrade, we monitor infrastructure health and business application metrics. A successful Terraform apply alone does not prove that the application is healthy.

Q15. Why do we need extra worker-node capacity during an upgrade?

Answer:

During a managed node-group upgrade, new worker nodes need to become available while existing nodes are being replaced.

Suppose the cluster has three nodes, and all are heavily utilized.

If Kubernetes cannot schedule replacement Pods, applications may experience disruption.

Therefore, we verify sufficient spare capacity.

Example:

scaling_config {
  desired_size = 3
  min_size     = 3
  max_size     = 6
}


We also check:

EC2 quotas.
Instance availability.
Subnet IP capacity.
Pod resource requests.
Autoscaler configuration.

Interview summary:

We ensure sufficient spare capacity so replacement nodes and application Pods can become healthy before old capacity is removed.

Q16. What is the difference between rolling upgrade and blue/green upgrade?

Answer:

Rolling upgrade

We upgrade the existing EKS cluster.

For example:

Existing EKS 1.32
       |
       v
Control plane 1.33
       |
       v
Worker nodes 1.33


Advantages:

Reuses existing infrastructure.
Generally lower temporary infrastructure cost.
No complete application migration required.

Challenges:

Existing cluster is modified.
Rollback may be constrained.
Node draining must be carefully managed.

Blue/green upgrade

We create a separate cluster running the target Kubernetes version.

Blue Cluster: Kubernetes 1.32

Green Cluster: Kubernetes 1.33


We deploy and validate applications on the green cluster.

Then gradually shift traffic to it.

Advantages:

Better isolation of the new environment.
Can validate the new cluster before shifting production traffic.
Existing cluster can remain available during migration.

Challenges:

Additional infrastructure cost.
Traffic migration complexity.
Stateful application and storage considerations.

Interview summary:

Rolling upgrades are commonly used for routine EKS version upgrades. Blue/green upgrades are useful when stronger isolation and recovery options are required.

Q17. Can we roll back an EKS upgrade?

Answer:

Rollback depends on which component was upgraded and the capabilities currently supported by AWS.

We distinguish between:

Control-plane version changes.
Managed node-group version changes.
Add-on updates.
Application deployments.

A Terraform configuration change alone is not a reliable rollback mechanism.

For example, changing the Terraform version variable back to the previous value does not guarantee that AWS can perform that downgrade.

Therefore, before upgrading, we verify the supported rollback options and prepare recovery procedures.

For critical environments, we may use blue/green cluster replacement so the previous cluster remains available during migration.

Interview summary:

We never assume an EKS version upgrade can be reversed simply by changing Terraform. We prepare a tested recovery strategy before starting production upgrades.

PART 3: Advanced and Scenario-Based Questions
Q18. During an EKS upgrade, new worker nodes are Ready, but application Pods remain Pending. How do you troubleshoot?

Answer:

First, we inspect the Pending Pods.

kubectl get pods -A

kubectl describe pod <pod-name> \
  -n <namespace>


We examine the Events section.

Possible causes include:

1. Insufficient CPU or memory

The new nodes do not have enough available resources.

Check:

kubectl top nodes


2. Node affinity mismatch

The Pod requires a node label that the replacement nodes do not have.

Check:

kubectl describe pod <pod-name>


3. Taints and tolerations

New nodes may have taints that prevent the Pod from being scheduled.

Check:

kubectl describe node <node-name>


4. Persistent volume restrictions

A Pod may require an EBS volume associated with a particular availability zone.

5. Pod IP exhaustion

The VPC CNI may not have sufficient available IP addresses.

Interview summary:

I first inspect Pod events to identify the scheduling failure. Then I check resource availability, node labels, taints, storage constraints, and VPC CNI networking before making changes.

Q19. During an EKS upgrade, an application starts returning HTTP 503 errors. What do you check?

Answer:

HTTP 503 errors can indicate that the load balancer or application routing layer cannot reach healthy backend targets.

I would investigate in this order.

Step 1: Check application Pods

kubectl get pods -n production


Step 2: Check Deployment availability

kubectl get deployment payment-service \
  -n production


Step 3: Check Service endpoints

kubectl get endpointslices \
  -n production


Step 4: Check readiness probes

kubectl describe pod <pod-name> \
  -n production


Step 5: Check AWS load-balancer targets

Verify that the ALB target group has healthy targets.

Step 6: Check application logs

kubectl logs deployment/payment-service \
  -n production


Step 7: Check recent node-draining activity

Determine whether too many application Pods became unavailable simultaneously.

Interview summary:

If 503 errors appear during an EKS upgrade, I verify Pod readiness, Service endpoints, ALB target health, and node-draining events. I stop further upgrade stages until application health is restored.

Q20. What happens if a node-group upgrade fails because of insufficient EC2 capacity?

Answer:

Managed node-group upgrades require replacement EC2 capacity.

If AWS cannot launch the required instances, the upgrade may fail.

Possible reasons include:

EC2 instance capacity shortages.
Service quota limits.
Insufficient subnet IP addresses.
Restrictive instance-type configuration.

We check node-group health:

aws eks describe-nodegroup \
  --cluster-name production-eks \
  --nodegroup-name production-workers


We also inspect EKS update errors and Auto Scaling activity.

Possible remediation:

Verify EC2 quotas.
Check subnet IP availability.
Review supported instance types.
Consider additional instance-type flexibility.
Resolve capacity constraints before retrying.

Interview summary:

When node replacement fails, I investigate EC2 capacity, quotas, subnet IP availability, and Auto Scaling errors before retrying the upgrade.

Q21. Your company has 10 production EKS clusters. How would you upgrade them safely?

Answer:

I would not upgrade all ten clusters simultaneously.

Instead, I would implement a staged rollout.

Stage 1: Preparation

Create an inventory containing:

Cluster name.
Region.
Kubernetes version.
Node-group versions.
Add-on versions.
Application criticality.
Upgrade readiness.

Stage 2: Lower-environment testing

Upgrade development and staging clusters.

Stage 3: Production canary

Select a lower-risk production cluster.

Upgrade it first.

Validate:

Application health.
Node readiness.
Add-ons.
Monitoring.
Business transactions.

Stage 4: Controlled rollout

Upgrade the remaining production clusters in batches.

Each cluster must pass predefined health checks before the next upgrade begins.

Stage 5: Final validation

Verify all clusters are running the approved versions.

Interview summary:

For multiple production EKS clusters, I use a controlled rollout strategy with staging validation, a production canary cluster, automated health checks, and approval gates between batches.

Q22. How do you automate EKS upgrades using Jenkins and Terraform?

Answer:

I would create a CI/CD pipeline with separate stages.

Stage 1: Checkout

Jenkins checks out the Terraform repository.

Stage 2: Validate

Run:

terraform fmt -check
terraform validate


Stage 3: Plan

terraform plan -out=eks-upgrade.tfplan


Stage 4: Approval

Require production approval.

Stage 5: Apply control-plane upgrade

terraform apply eks-upgrade.tfplan


Stage 6: Health checks

Verify:

aws eks describe-cluster \
  --name production-eks

kubectl get nodes


Stage 7: Add-on and node-group upgrades

Execute separately approved Terraform plans.

Stage 8: Post-upgrade validation

Run application smoke tests and verify monitoring metrics.

Important production considerations:

Use secure Jenkins credentials or IAM role-based authentication.
Use remote Terraform state and locking.
Preserve Terraform plan artifacts securely.
Require approval before production changes.
Stop the pipeline if validation fails.

Interview summary:

We automate EKS upgrades through Jenkins and Terraform, using separate upgrade stages, approval gates, Terraform state locking, health checks, and application validation.

Q23. What happens if the EKS control plane is upgraded but worker nodes remain on the older Kubernetes version?

Answer:

Kubernetes supports certain version differences between the control plane and kubelet.

Therefore, worker nodes do not necessarily need to be upgraded at exactly the same moment as the control plane.

For example:

Control plane: 1.33

Worker nodes: 1.32


This can be a valid intermediate state during the upgrade.

However, version compatibility rules must be respected.

We should not leave nodes on older versions indefinitely.

After validating the control plane, we upgrade worker nodes to the approved version.

Interview summary:

Temporary version differences between the EKS control plane and worker nodes are expected during upgrades, provided they comply with Kubernetes and EKS version compatibility requirements.

Q24. How do you ensure zero downtime for a critical payment application during an EKS upgrade?

Answer:

For a critical payment application, I would focus on both infrastructure and application-level availability.

1. Multiple replicas

Run sufficient replicas to tolerate node disruption.

replicas: 3


2. PodDisruptionBudget

apiVersion: policy/v1
kind: PodDisruptionBudget

metadata:
  name: payment-pdb

spec:
  minAvailable: 2

  selector:
    matchLabels:
      app: payment


3. Readiness probes

Ensure Pods receive traffic only when ready.

4. Availability-zone distribution

Spread application Pods across multiple nodes and availability zones.

5. Graceful shutdown

Allow existing requests to complete before containers terminate.

6. Sufficient spare capacity

Ensure replacement Pods can be scheduled.

7. Conservative node updates

update_config {
  max_unavailable = 1
}


8. Application monitoring

Monitor:

Payment success rate.
HTTP errors.
Latency.
Failed transactions.
Load-balancer target health.

9. Controlled rollout

Upgrade one node group or cluster at a time, validating the application between stages.

Interview summary:

For a payment application, zero-downtime upgrades require more than Kubernetes configuration. We combine replicas, PDBs, readiness probes, graceful shutdown, multi-AZ distribution, spare capacity, and continuous transaction monitoring.

Q25. What is the biggest mistake DevOps engineers make during an EKS upgrade?

Answer:

One of the biggest mistakes is treating an EKS upgrade as only a Kubernetes version change.

For example:

version = "1.33"


Then immediately running:

terraform apply


without checking application compatibility or cluster readiness.

This can cause problems such as:

Incompatible Kubernetes APIs.
Unhealthy add-ons.
Failed node draining.
Pending application Pods.
Insufficient replacement capacity.
Application traffic errors.
Unexpected Terraform changes.

A production-grade upgrade requires preparation, staged execution, monitoring, and recovery planning.

Interview summary:

The biggest mistake is upgrading infrastructure without validating application readiness. A successful EKS upgrade means the cluster is healthy and customer-facing applications continue functioning correctly.

Most Important Questions to Prepare First

If you're preparing for a DevOps interview, prioritize these ten questions:

Priority	Question
1	Explain the complete EKS upgrade process in production.
2	How do you upgrade EKS using Terraform?
3	How do you achieve zero downtime during worker-node upgrades?
4	What is the difference between control-plane and node-group upgrades?
5	Why are PodDisruptionBudgets important?
6	What happens internally during a managed node-group upgrade?
7	How do you troubleshoot a failed EKS upgrade?
8	How do you handle add-on compatibility?
9	How do you manage rollback and recovery?
10	How do you automate upgrades across multiple production clusters?
Final Interview Answer: Explain Your EKS Upgrade Experience

You can use this as a model answer, adapting it to your actual project experience:

"In our AWS environment, we manage EKS infrastructure using Terraform.

Whenever a Kubernetes upgrade is required, we first review the target version, deprecated APIs, EKS upgrade insights, node-group compatibility, and add-on versions.

We verify that applications have sufficient replicas, readiness probes, PodDisruptionBudgets, and available worker-node capacity.

We first perform the upgrade in development and staging environments.

After successful testing, we upgrade the production EKS control plane through Terraform.

Once the control plane is healthy, we upgrade the required add-ons and managed node groups in controlled stages.

During node upgrades, EKS replaces worker nodes and Kubernetes reschedules application Pods.

We continuously monitor application latency, HTTP errors, Pod health, node readiness, and load-balancer targets.

If an issue occurs, we stop subsequent rollout stages, investigate the failure, and follow our tested recovery procedure.

Our main objective is to upgrade Kubernetes while maintaining application availability and minimizing customer impact."

Key takeaway: For EKS upgrade interviews, concentrate on Terraform version management, control-plane upgrades, rolling node replacements, PDBs, add-on compatibility, troubleshooting, and recovery strategies. These concepts connect the entire production upgrade process.