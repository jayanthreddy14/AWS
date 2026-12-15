To perform a zero-downtime Amazon EKS upgrade using Terraform, update your cluster in three controlled phases—Control Plane first, Add-ons second, and Worker Nodes third—using -target flags so Terraform does not try to upgrade everything simultaneously.
The steps below use the standard community terraform-aws-modules/eks/aws module (and apply similarly to native aws_eks_* resources).

Phase 1: Configure Terraform for Zero-Downtime Rolling Updates

Before running an upgrade, ensure your Managed Node Group block has update_config configured so AWS replaces nodes gradually (e.g., 1 node at a time) rather than tearing down multiple nodes at once:
hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name    = "prod-eks-cluster"
  cluster_version = "1.31" # <-- Step 1: You will bump this to "1.32"

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  # Core EKS Managed Add-ons
  cluster_addons = {
    vpc-cni = {
      most_recent = true
    }
    coredns = {
      most_recent = true
    }
    kube-proxy = {
      most_recent = true
    }
    aws-ebs-csi-driver = {
      most_recent = true
    }
  }

  eks_managed_node_groups = {
    general = {
      instance_types = ["m6i.large"]
      min_size       = 3
      max_size       = 6
      desired_size   = 3

      # Controls zero-downtime rolling replacement
      update_config = {
        max_unavailable = 1
      }

      # Ensure your apps have PodDisruptionBudgets (PDBs) so drain waits safely
      force_update_version = false
    }
  }
}
Use code with caution.
(Note: Keep force_update_version = false in production so EKS respects your PodDisruptionBudgets during node drains instead of forcefully killing pods.)

Phase 2: Execute the 3-Stage Upgrade with Terraform

Always upgrade one minor version at a time (for example, 1.31 → 1.32).

Step 1: Upgrade Only the Control Plane

Update cluster_version in your .tf file:
hcl
  cluster_version = "1.32"
Use code with caution.
Run terraform apply targeting only the EKS cluster resource so node groups stay untouched while the control plane updates (~10–15 minutes):
bash
terraform plan -target=module.eks.aws_eks_cluster.this[0]
terraform apply -target=module.eks.aws_eks_cluster.this[0]
Use code with caution.

Step 2: Upgrade Core EKS Add-ons

Once the control plane finishes upgrading, apply the add-on updates (vpc-cni, coredns, kube-proxy, aws-ebs-csi-driver):
bash
terraform plan -target=module.eks.aws_eks_addon.this
terraform apply -target=module.eks.aws_eks_addon.this
Use code with caution.
(If you manage the AWS Load Balancer Controller or Karpenter via the Terraform helm_release provider, update their chart versions in a separate targeted apply right after this step.)

Step 3: Upgrade Worker Nodes (Choose Rolling or Blue-Green)

• Option A: In-Place Rolling Upgrade (Standard)
Run a full terraform apply now that the control plane and add-ons are on 1.32:bash
terraform plan
terraform apply
Use code with caution.
Terraform updates the Managed Node Group version. AWS launches a new 1.32 node, cordons one 1.31 node, gracefully drains pods respecting your PDBs, and terminates the old node one by one.
• Option B: Blue-Green Node Group Upgrade (Safest for Critical Prod)
	1. Add a second node group (general_v2) in your eks_managed_node_groups map while keeping general unchanged, then run terraform apply.
	2. Cordon the old nodes (kubectl cordon -l https://amazonaws.com) and drain them gradually at your own pace.
	3. Once all pods are healthy on general_v2, remove the old general block from Terraform and run terraform apply to delete the old servers.

Phase 3: Verify in Kubernetes

After terraform apply completes, confirm that all nodes and system pods match the new version:
bash
kubectl get nodes -o wide
kubectl get pods -n kube-system
Use code with caution.

