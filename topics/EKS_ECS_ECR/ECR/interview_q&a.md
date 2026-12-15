Here are the most commonly asked interview questions on Amazon Elastic Container Registry (ECR), grouped by topic along with key points to include in your answers

Core Concepts & Architecture

• What is Amazon ECR and how does it differ from Docker Hub? ECR is a fully managed, AWS-native container registry used to store, manage, and deploy Docker and Open Container Initiative (OCI) images. Unlike Docker Hub, it integrates directly with AWS IAM for granular access control, uses S3 under the hood for high availability, and avoids external network hops when pulling images to ECS or EKS.

• What is the difference between a Registry and a Repository in ECR? Each AWS account comes with a single default private registry per region. Inside that registry, you create multiple repositories—one for each application or microservice—to store different versions (tags) of that specific container image.

• What is the standard ECR image URI format? It follows the pattern: <aws_account_id>.dkr.ecr.<region>about:sanitized<repository_name>:<tag> (e.g., https://amazonaws.com).

• What is the difference between Public and Private repositories in ECR? Private repositories require IAM authentication and keep images restricted to your AWS account or authorized cross-account principals. Public repositories (Amazon ECR Public) allow anyone on the internet to pull images without authentication, though pushing still requires IAM permissions. 

Authentication & Image Operations

• How do you authenticate Docker with ECR to push or pull images? ECR does not use static Docker passwords. Instead, you use the AWS CLI to generate a temporary authorization token (valid for 12 hours) and pipe it into the docker login command
bash
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <account_id>.dkr.ecr.<region>.amazonaws.com
Use code with caution.


• What are the exact steps to push a local Docker image to ECR?
	1. Authenticate Docker with the ECR registry.
	2. Create the target repository in ECR (if it doesn't exist).
	3. Tag the local image with the full ECR repository URI using docker tag.
	4. Push the image using docker push

    
• How does Amazon ECS or EKS pull images from ECR without running docker login? You attach an IAM execution role (such as the ECS Task Execution Role or EKS Node Instance Role) with the AmazonEC2ContainerRegistryReadOnly policy. The container runtime automatically fetches temporary credentials via AWS IAM to pull the image.

Security & Governance

• What is Image Tag Immutability, and why is it important? When enabled on a repository, tag immutability prevents existing image tags (like v1.0 or prod) from being overwritten by a newer push. This guarantees deployment consistency, prevents accidental rollbacks to broken builds, and helps with auditing.

• How does ECR image scanning work? ECR scans container images for software vulnerabilities (CVEs). You can choose between Basic Scanning (uses the open-source Clair engine and runs manually or on push) and Enhanced Scanning (integrates with Amazon Inspector for continuous, automated scanning of both OS packages and programming language dependencies).

• How do you encrypt images stored in ECR? By default, ECR encrypts images at rest using AES-256 keys managed by Amazon S3. For stricter compliance, you can configure repositories to use customer-managed keys via AWS KMS.
• How do you grant another AWS account access to pull images from your ECR repository? You configure a Repository Policy (a resource-based IAM policy) on the specific ECR repository that allows the target AWS account ID (Principal) to perform actions like ecr:GetDownloadUrlForLayer, ecr:BatchGetImage, and ecr:BatchCheckLayerAvailability. [1] (https://www.linkedin.com/posts/abhishek-singh-abhi-02208a153_aws-devops-ecr-activity-7384088017449369600-pf2P)

Optimization & Scenario-Based Questions

• What are ECR Lifecycle Policies, and how do they save costs? Lifecycle policies are automated rules that expire and delete unused or old container images based on criteria like image age, tag prefixes (e.g., dev-*), or total image count. Since ECR charges for storage per GB/month, lifecycle policies prevent orphaned or outdated builds from inflating your AWS bill.

• What are Pull Through Cache rules? They allow you to cache images from upstream public registries (like Docker Hub, Quay, or Kubernetes registry) inside your private ECR registry. When a service pulls an image, ECR fetches it once, stores it locally, and keeps it synced—improving pull speeds and avoiding public registry rate limits.

• How do you handle cross-region disaster recovery for container images? You enable Cross-Region Replication (CRR) in your ECR registry settings. Whenever an image is pushed to your primary region, ECR automatically replicates it to one or more destination regions.

• Scenario: Your ECS task is failing with a CannotPullContainerError or AccessDenied when pulling from ECR. How do you troubleshoot it?
	• Check that the ECS Task Execution Role has ecr:GetAuthorizationToken and read permissions for the repository.
	• Verify that the image tag specified in the task definition actually exists in ECR.
	• If running in a private subnet without internet access, confirm that a NAT Gateway or VPC Endpoints (com.amazonaws.<region>.ecr.api, com.amazonaws.<region>.ecr.dkr, and an S3 Gateway Endpoint) are properly configured.

