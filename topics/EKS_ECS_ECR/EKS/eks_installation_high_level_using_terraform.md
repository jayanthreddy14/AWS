How to Create an AWS EKS Cluster Using Terraform (Step-by-Step)

Let's create an AWS EKS cluster using Terraform with a modular structure, similar to how DevOps teams organize infrastructure in production.

We will create:

VPC
Public and private subnets
Internet Gateway
NAT Gateway
Route tables
EKS control plane
IAM roles
EKS managed worker-node group
EKS add-ons
Kubernetes access using kubectl

I'll explain what each component does and how everything connects.

1. Understand the Architecture

Our example will use:

Component	Configuration
AWS Region	ap-south-1
VPC CIDR	10.0.0.0/16
Availability Zones	2
Public Subnets	2
Private Subnets	2
EKS Cluster	dev-eks
Kubernetes Version	Configurable
Worker Nodes	2
EC2 Instance Type	t3.medium
Node Group	dev-workers
Networking	Private worker nodes

AWS EKS requires a suitable VPC and at least two subnets in different Availability Zones.

How the infrastructure connects
AWS Account
    |
    v
VPC (10.0.0.0/16)
    |
    +--------------------------+
    |                          |
    v                          v
Public Subnets            Private Subnets
    |                          |
    |                          +-- Worker Node 1
    |                          |       |
    |                          |       +-- Application Pods
    |                          |
    |                          +-- Worker Node 2
    |                                  |
    |                                  +-- Application Pods
    |
    +-- NAT Gateway
    |
    +-- Internet Gateway

EKS Control Plane (AWS Managed)
    |
    +-- Kubernetes API Server
    +-- Scheduler
    +-- Controllers
    |
    v
Worker Nodes


Important: The EKS control plane is managed by AWS. We do not manually create EC2 instances for the Kubernetes control plane.

2. Prerequisites

Before starting, install:

Terraform
AWS CLI
kubectl

Configure AWS credentials using an appropriate IAM identity or assumed role.

For local learning:

aws configure


For production, prefer temporary credentials through IAM Identity Center or an approved role-assumption mechanism.

Verify your AWS identity:

aws sts get-caller-identity


Example:

{
  "UserId": "EXAMPLE",
  "Account": "123456789012",
  "Arn": "arn:aws:iam::123456789012:user/devops"
}


Your IAM identity needs permissions to manage the AWS resources used in this example.

3. Terraform Project Structure

We'll use Terraform modules.

terraform-eks/
|
|-- modules/
|   |
|   |-- vpc/
|   |   |-- main.tf
|   |   |-- variables.tf
|   |   |-- outputs.tf
|   |
|   |-- eks/
|   |   |-- main.tf
|   |   |-- variables.tf
|   |   |-- outputs.tf
|   |
|   |-- node-group/
|       |-- main.tf
|       |-- variables.tf
|
|-- environments/
    |
    |-- dev/
        |-- main.tf
        |-- variables.tf
        |-- terraform.tfvars
        |-- providers.tf
        |-- outputs.tf


For this example, Terraform will create the infrastructure in one environment.

In production, you would normally add a remote state backend, CI/CD approval gates, monitoring, and stricter security controls.

4. Create the VPC Module

File:

modules/vpc/main.tf

resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr

  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "${var.environment}-vpc"
  }
}

# Public subnets
resource "aws_subnet" "public" {
  count = length(var.availability_zones)

  vpc_id = aws_vpc.main.id

  cidr_block = cidrsubnet(var.vpc_cidr, 8, count.index)

  availability_zone = var.availability_zones[count.index]

  map_public_ip_on_launch = true

  tags = {
    Name = "${var.environment}-public-${count.index + 1}"

    "kubernetes.io/role/elb" = "1"
  }
}

# Private subnets
resource "aws_subnet" "private" {
  count = length(var.availability_zones)

  vpc_id = aws_vpc.main.id

  cidr_block = cidrsubnet(
    var.vpc_cidr,
    8,
    count.index + length(var.availability_zones)
  )

  availability_zone = var.availability_zones[count.index]

  tags = {
    Name = "${var.environment}-private-${count.index + 1}"

    "kubernetes.io/role/internal-elb" = "1"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "${var.environment}-igw"
  }
}

# Public route table
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"

    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name = "${var.environment}-public-rt"
  }
}

# Associate public subnets
resource "aws_route_table_association" "public" {
  count = length(aws_subnet.public)

  subnet_id = aws_subnet.public[count.index].id

  route_table_id = aws_route_table.public.id
}

# Elastic IP for NAT Gateway
resource "aws_eip" "nat" {
  domain = "vpc"

  depends_on = [
    aws_internet_gateway.main
  ]
}

# NAT Gateway
resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id

  subnet_id = aws_subnet.public[0].id

  depends_on = [
    aws_internet_gateway.main
  ]

  tags = {
    Name = "${var.environment}-nat"
  }
}

# Private route table
resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"

    nat_gateway_id = aws_nat_gateway.main.id
  }

  tags = {
    Name = "${var.environment}-private-rt"
  }
}

# Associate private subnets
resource "aws_route_table_association" "private" {
  count = length(aws_subnet.private)

  subnet_id = aws_subnet.private[count.index].id

  route_table_id = aws_route_table.private.id
}

Explanation

VPC: Creates the network where EKS worker nodes run.

Public subnets: Provide connectivity for public-facing resources and the NAT Gateway.

Private subnets: Host the EKS worker nodes.

Internet Gateway: Provides internet connectivity for resources with suitable public routing and addressing.

NAT Gateway: Allows private instances to initiate outbound internet connections without directly exposing those instances to inbound internet traffic.

Route tables: Determine where subnet traffic is forwarded.

For simplicity, this example uses one NAT Gateway. For higher availability in production, consider one NAT Gateway per Availability Zone.

VPC variables.tf
variable "environment" {
  type = string
}

variable "vpc_cidr" {
  type = string
}

variable "availability_zones" {
  type = list(string)
}

VPC outputs.tf
output "vpc_id" {
  value = aws_vpc.main.id
}

output "private_subnet_ids" {
  value = aws_subnet.private[*].id
}

output "public_subnet_ids" {
  value = aws_subnet.public[*].id
}


These outputs allow the EKS module to use the subnets created by the VPC module.

5. Create the EKS Module

Now we create the Kubernetes control plane.

File:

modules/eks/main.tf

Step 1: Create the EKS IAM role
resource "aws_iam_role" "eks_cluster" {
  name = "${var.environment}-eks-cluster-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"

    Statement = [
      {
        Effect = "Allow"

        Principal = {
          Service = "eks.amazonaws.com"
        }

        Action = "sts:AssumeRole"
      }
    ]
  })
}

Why is this role required?

EKS needs permissions to manage AWS resources associated with the Kubernetes cluster.

The cluster IAM role is assumed by the EKS service.

Attach the required policy:

resource "aws_iam_role_policy_attachment" "eks_cluster" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"

  role = aws_iam_role.eks_cluster.name
}

Step 2: Create the EKS cluster
resource "aws_eks_cluster" "main" {
  name = var.cluster_name

  role_arn = aws_iam_role.eks_cluster.arn

  version = var.kubernetes_version

  access_config {
    authentication_mode = "API_AND_CONFIG_MAP"
  }

  vpc_config {
    subnet_ids = var.private_subnet_ids

    endpoint_private_access = true
    endpoint_public_access  = true

    public_access_cidrs = var.api_access_cidrs
  }

  enabled_cluster_log_types = [
    "api",
    "audit",
    "authenticator",
    "controllerManager",
    "scheduler"
  ]

  depends_on = [
    aws_iam_role_policy_attachment.eks_cluster
  ]

  tags = {
    Environment = var.environment
  }
}

Explanation
Terraform argument	Purpose
name	EKS cluster name
role_arn	IAM role used by EKS
version	Kubernetes version
subnet_ids	Subnets associated with the cluster
endpoint_private_access	Enables private API endpoint access
endpoint_public_access	Enables public API endpoint access
public_access_cidrs	Restricts allowed public API source IPs
enabled_cluster_log_types	Enables control-plane logs

Security note: For production, prefer private endpoint access through an approved network path. If public endpoint access is necessary, restrict it to trusted IP ranges rather than allowing the entire internet.

EKS variables.tf
variable "cluster_name" {
  type = string
}

variable "kubernetes_version" {
  type = string
}

variable "private_subnet_ids" {
  type = list(string)
}

variable "environment" {
  type = string
}

variable "api_access_cidrs" {
  type = list(string)
}

EKS outputs.tf
output "cluster_name" {
  value = aws_eks_cluster.main.name
}

output "cluster_endpoint" {
  value = aws_eks_cluster.main.endpoint
}

output "cluster_certificate_authority" {
  value = aws_eks_cluster.main.certificate_authority[0].data
}

6. Create the Worker-Node Module

The EKS control plane alone is not enough to run our application Pods.

We need compute capacity.

For this example, we'll use an EKS managed node group.

Terraform supports this through the aws_eks_node_group resource.

File:

modules/node-group/main.tf

Step 1: Create the worker-node IAM role
resource "aws_iam_role" "node" {
  name = "${var.environment}-eks-node-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"

    Statement = [
      {
        Effect = "Allow"

        Principal = {
          Service = "ec2.amazonaws.com"
        }

        Action = "sts:AssumeRole"
      }
    ]
  })
}

Step 2: Attach IAM policies
resource "aws_iam_role_policy_attachment" "worker_node" {
  role = aws_iam_role.node.name

  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
}

resource "aws_iam_role_policy_attachment" "ecr_readonly" {
  role = aws_iam_role.node.name

  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPullOnly"
}


These permissions support node operation and pulling container images from Amazon ECR.

For VPC CNI, use a dedicated IAM role with EKS Pod Identity or IRSA where appropriate, rather than unnecessarily granting networking permissions to every node.

Step 3: Create the managed node group
resource "aws_eks_node_group" "main" {
  cluster_name = var.cluster_name

  node_group_name = "${var.environment}-workers"

  node_role_arn = aws_iam_role.node.arn

  subnet_ids = var.private_subnet_ids

  instance_types = ["t3.medium"]

  capacity_type = "ON_DEMAND"

  version = var.kubernetes_version

  scaling_config {
    desired_size = 2
    min_size     = 2
    max_size     = 4
  }

  update_config {
    max_unavailable = 1
  }

  depends_on = [
    aws_iam_role_policy_attachment.worker_node,
    aws_iam_role_policy_attachment.ecr_readonly
  ]

  tags = {
    Environment = var.environment
  }
}

Explanation

instance_types

instance_types = ["t3.medium"]


Creates worker nodes using the specified EC2 instance type.

capacity_type

capacity_type = "ON_DEMAND"


Uses On-Demand EC2 capacity.

desired_size

desired_size = 2


Requests two worker nodes.

min_size

min_size = 2


Sets the minimum node-group size.

max_size

max_size = 4


Sets the maximum node-group size.

update_config

max_unavailable = 1


Limits unavailable nodes during managed node-group updates.

Node-group variables.tf
variable "cluster_name" {
  type = string
}

variable "private_subnet_ids" {
  type = list(string)
}

variable "environment" {
  type = string
}

variable "kubernetes_version" {
  type = string
}

7. Connect All Modules in the Dev Environment

Now we connect the VPC, EKS, and node-group modules.

File:

environments/dev/providers.tf

terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}


File:

environments/dev/main.tf

module "vpc" {
  source = "../../modules/vpc"

  environment = var.environment

  vpc_cidr = var.vpc_cidr

  availability_zones = var.availability_zones
}

module "eks" {
  source = "../../modules/eks"

  environment = var.environment

  cluster_name = var.cluster_name

  kubernetes_version = var.kubernetes_version

  private_subnet_ids = module.vpc.private_subnet_ids

  api_access_cidrs = var.api_access_cidrs
}

module "node_group" {
  source = "../../modules/node-group"

  environment = var.environment

  cluster_name = module.eks.cluster_name

  kubernetes_version = var.kubernetes_version

  private_subnet_ids = module.vpc.private_subnet_ids
}

How the modules connect

The VPC module creates the network and exports the private subnet IDs.

module.vpc.private_subnet_ids


The EKS module uses those subnet IDs to create the cluster.

The node-group module uses the same private subnet IDs to launch worker nodes.

The node-group module also gets the EKS cluster name from:

module.eks.cluster_name


This creates a Terraform dependency between the node group and the EKS cluster.

8. Define Environment Variables

File:

environments/dev/variables.tf

variable "aws_region" {
  type = string
}

variable "environment" {
  type = string
}

variable "cluster_name" {
  type = string
}

variable "kubernetes_version" {
  type = string
}

variable "vpc_cidr" {
  type = string
}

variable "availability_zones" {
  type = list(string)
}

variable "api_access_cidrs" {
  type = list(string)
}


File:

environments/dev/terraform.tfvars

aws_region = "ap-south-1"

environment = "dev"

cluster_name = "dev-eks"

# Replace with a currently supported EKS Kubernetes version.
kubernetes_version = "1.33"

vpc_cidr = "10.0.0.0/16"

availability_zones = [
  "ap-south-1a",
  "ap-south-1b"
]

# Replace with your trusted public IP/CIDR.
api_access_cidrs = [
  "203.0.113.10/32"
]


The Kubernetes version is an example, not a recommendation to deploy that particular version. Confirm support before applying.

Also replace the example public IP with your actual trusted IP address.

9. Configure Terraform Outputs

File:

environments/dev/outputs.tf

output "cluster_name" {
  value = module.eks.cluster_name
}

output "cluster_endpoint" {
  value = module.eks.cluster_endpoint
}

output "vpc_id" {
  value = module.vpc.vpc_id
}

output "private_subnet_ids" {
  value = module.vpc.private_subnet_ids
}


These outputs help identify the resources Terraform created.

10. Deploy the EKS Cluster

Navigate to the dev environment:

cd terraform-eks/environments/dev

Step 1: Initialize Terraform
terraform init


Terraform initializes the providers and modules.

Step 2: Format Terraform code
terraform fmt -recursive

Step 3: Validate configuration
terraform validate

Step 4: Review the plan
terraform plan -out=eks.tfplan


Review the resources Terraform intends to create.

Step 5: Apply
terraform apply eks.tfplan


Terraform creates the infrastructure according to the dependency graph.

The intended order is:

VPC and networking.
EKS cluster IAM role.
EKS control plane.
Worker-node IAM role.
Managed node group.

Some independent resources may be created in parallel.

11. Connect to EKS Using kubectl

After Terraform successfully creates the cluster:

aws eks update-kubeconfig \
  --region ap-south-1 \
  --name dev-eks


Check connectivity:

kubectl get nodes


Expected example:

NAME                         STATUS   ROLES    AGE
ip-10-0-2-100.ec2.internal   Ready    <none>   5m
ip-10-0-3-110.ec2.internal   Ready    <none>   5m


Check cluster Pods:

kubectl get pods -A


If nodes are not Ready, investigate node IAM permissions, network routing, EKS add-ons, and cluster access configuration.

12. Install and Verify EKS Add-ons

The main EKS add-ons to consider are:

Amazon VPC CNI
CoreDNS
kube-proxy
Amazon EBS CSI driver

You can manage these explicitly through Terraform.

Example:

resource "aws_eks_addon" "coredns" {
  cluster_name = module.eks.cluster_name

  addon_name = "coredns"
}

resource "aws_eks_addon" "kube_proxy" {
  cluster_name = module.eks.cluster_name

  addon_name = "kube-proxy"
}


For a production setup, I recommend explicitly managing compatible add-on versions and their IAM permissions.

Be careful not to create duplicate Terraform-managed resources for add-ons that already exist in the cluster.

Check installed add-ons:

aws eks list-addons \
  --cluster-name dev-eks \
  --region ap-south-1

13. Deploy a Test Application

Once your cluster is healthy, test Kubernetes scheduling.

Create nginx.yaml:

apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx

spec:
  replicas: 2

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:stable

          ports:
            - containerPort: 80


Apply:

kubectl apply -f nginx.yaml


Verify:

kubectl get deployments

kubectl get pods -o wide


Test the Deployment locally:

kubectl port-forward deployment/nginx 8080:80


Open another terminal:

curl http://localhost:8080


If the application responds, you have verified that the cluster can schedule and run a basic workload.

14. What Should Change for a Real Production Environment?

The code above is a modular learning example.

For a production-grade EKS environment, I recommend adding:

Component	Production recommendation
VPC	Multiple availability zones
NAT Gateway	Consider one per AZ
EKS endpoint	Private access preferred
Worker nodes	Multiple node groups where appropriate
IAM	Least privilege and EKS access entries
Terraform state	Remote S3 backend with locking
EKS add-ons	Explicit compatible versions
VPC CNI	Dedicated IAM identity
EBS CSI	Dedicated IAM identity
Load balancing	AWS Load Balancer Controller
Autoscaling	Karpenter or Cluster Autoscaler
Logging	EKS control-plane logs
Monitoring	CloudWatch, Prometheus, Grafana
Security	KMS, network policies, security controls
CI/CD	Approved Terraform pipelines
Applications	Helm or GitOps deployments

For production, the API authentication mode with properly managed EKS access entries is also worth considering instead of relying on the legacy aws-auth ConfigMap.

15. Interview Question: Explain How Terraform Creates an EKS Cluster

Question: How do you provision an AWS EKS cluster using Terraform in your project?

Answer:

"In our project, we use Terraform modules to provision AWS EKS infrastructure.

First, we create the VPC with public and private subnets across multiple availability zones.

We configure the Internet Gateway, NAT Gateway, and route tables so that private worker nodes can access required AWS services.

Next, we create the IAM role for the EKS control plane and attach the required permissions.

Using the aws_eks_cluster resource, we provision the Kubernetes control plane and configure networking, logging, and cluster access.

After that, we create a separate IAM role for EC2 worker nodes.

We use the aws_eks_node_group resource to provision managed worker nodes inside private subnets.

We configure the instance types, desired capacity, scaling limits, and node-update settings.

We also configure EKS add-ons such as VPC CNI, CoreDNS, and kube-proxy.

Finally, we execute Terraform through an approved pipeline and verify the cluster using AWS CLI and kubectl.

For production, we maintain separate environments, remote Terraform state, restricted IAM permissions, monitoring, and controlled deployment processes."

Important: How Terraform Resources Connect

Remember these four relationships:

1. VPC to EKS

subnet_ids = module.vpc.private_subnet_ids


The EKS cluster uses subnets created by the VPC module.

2. IAM role to EKS

role_arn = aws_iam_role.eks_cluster.arn


The EKS service assumes this role to manage AWS resources.

3. EKS to node group

cluster_name = module.eks.cluster_name


The managed node group belongs to the EKS cluster.

4. Private subnets to worker nodes

subnet_ids = module.vpc.private_subnet_ids


Worker-node EC2 instances launch inside private subnets.

Final takeaway: Terraform creates and connects the AWS networking, IAM, EKS control plane, and worker-node infrastructure. AWS manages the EKS control plane, while the worker nodes provide compute capacity for Kubernetes application Pods.