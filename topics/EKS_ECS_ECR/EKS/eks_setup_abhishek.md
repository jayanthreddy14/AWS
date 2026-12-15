
Setting up Amazon EKS with AWS Fargate allows you to run Kubernetes pods serverlessly without provisioning or managing EC2 worker nodes. Every pod scheduled onto Fargate runs inside its own isolated microVM. [1] (https://www.dash0.com/guides/running-aws-eks-on-fargate-a-practical-guide), [2] (https://souravkarmakar96.medium.com/deploy-amazon-eks-cluster-with-fargate-linux-nodes-through-eksctl-49ebd38036f5)

Prerequisites & Key Fargate Rules

Before starting, ensure you have AWS CLI v2, eksctl, and kubectl installed and configured with Administrator/EKS permissions. Keep these critical Fargate constraints in mind: [1] (https://docs.aws.amazon.com/eks/latest/eksctl/tutorial.html)
• Private Subnets Only: Fargate pods can only run in private subnets that have outbound internet access via a NAT Gateway (or VPC endpoints) to pull container images.
• No EBS Volumes or DaemonSets: Fargate does not support Amazon EBS persistent volumes (use Amazon EFS instead) or Kubernetes DaemonSets. [1] (https://docs.aws.amazon.com/eks/latest/userguide/fargate-getting-started.html), [2] (https://dev.to/aws-builders/aws-eks-quick-setup-3p6o), [3] (https://www.youtube.com/watch?v=Ec3mm6d8FAI&t=331)

Step 1: Create the EKS Cluster with Fargate Enabled

Using eksctl is the cleanest way to bootstrap a Fargate-only cluster because it automatically creates the VPC (with public and private subnets), the Fargate Pod Execution IAM Role, and default Fargate profiles for default and kube-system (so CoreDNS runs on Fargate). [1] (https://souravkarmakar96.medium.com/deploy-amazon-eks-cluster-with-fargate-linux-nodes-through-eksctl-49ebd38036f5)
bash
eksctl create cluster \
  --name my-fargate-cluster \
  --region us-east-1 \
  --fargate
Use code with caution.
(This takes roughly 15–20 minutes via CloudFormation.) [1] (https://aws.plainenglish.io/navigate-aws-eks-with-fargate-a-hands-on-project-guide-to-seamless-kubernetes-deployment-and-39bae6600127)
Once complete, update your local kubeconfig so kubectl points to the new cluster:
bash
aws eks update-kubeconfig --name my-fargate-cluster --region us-east-1
Use code with caution.

Step 2: Associate the IAM OIDC Provider

To allow your Fargate pods and AWS controllers (like the Load Balancer Controller) to assume IAM roles securely via IRSA, associate an OIDC provider with your cluster: [1] (https://blog.devops.dev/streamlined-deployment-leveraging-aws-eks-and-fargate-e3d046263f4a)
bash
eksctl utils associate-iam-oidc-provider \
  --cluster my-fargate-cluster \
  --region us-east-1 \
  --approve
Use code with caution.

Step 3: Create a Custom Fargate Profile for Your Application

A Fargate Profile tells the EKS scheduler which pods should run on Fargate based on their namespace and optional labels. Create a dedicated namespace and Fargate profile for your application: [1] (https://www.youtube.com/watch?v=KahZJkMpcEw&t=255)
bash
kubectl create namespace prod-apps

eksctl create fargateprofile \
  --cluster my-fargate-cluster \
  --region us-east-1 \
  --name fp-prod-apps \
  --namespace prod-apps
Use code with caution.
(Note: If you also want to filter by labels, append --labels env=prod.)

Step 4: Install the AWS Load Balancer Controller (Required for Ingress)

Because Fargate pods do not use traditional EC2 NodePort services, you need the AWS Load Balancer Controller to provision an Application Load Balancer (ALB) in ip target mode. [1] (https://dev.to/aws-builders/deploying-simple-application-to-eks-on-fargate-5ee2)
1. Download the IAM policy and create the IAM role/ServiceAccount:bash
curl -O https://githubusercontent.com

aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json

eksctl create iamserviceaccount \
  --cluster=my-fargate-cluster \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --attach-policy-arn=arn:aws:iam::<YOUR_AWS_ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --override-existing-serviceaccounts \
  --region us-east-1 \
  --approve
Use code with caution.
2. Install the controller via Helm (passing your VPC ID so it doesn't try to query EC2 instance metadata, which doesn't exist on Fargate):bash
helm repo add eks https://github.io
helm repo update

# Get your VPC ID
VPC_ID=$(aws eks describe-cluster --name my-fargate-cluster --region us-east-1 --query "cluster.resourcesVpcConfig.vpcId" --output text)

helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=my-fargate-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=us-east-1 \
  --set vpcId=$VPC_ID
Use code with caution.

Step 5: Deploy an Application & Expose It via ALB

Create a file named nginx-fargate.yaml targeting the prod-apps namespace:
yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app
  namespace: prod-apps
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
          image: public.ecr.aws/nginx/nginx:alpine
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            limits:
              cpu: "500m"
              memory: "1Gi"
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: prod-apps
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
  namespace: prod-apps
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: nginx-service
                port:
                  number: 80
Use code with caution.
Apply the manifest:
bash
kubectl apply -f nginx-fargate.yaml
Use code with caution.

Step 6: Verify Nodes, Pods, and Ingress URL

1. Check that Fargate provisioned serverless microVM nodes (each pod appears as its own fargate-ip-... node):bash
kubectl get nodes
kubectl get pods -n prod-apps -o wide
Use code with caution.
2. Retrieve the ALB DNS endpoint:bash
kubectl get ingress -n prod-apps
Use code with caution.
Copy the ADDRESS URL (e.g., https://amazonaws.com) and open it in your browser once the ALB status becomes active.

Step 7: Clean Up Resources (Avoid Ongoing Charges)

To tear down the cluster cleanly:
bash
kubectl delete -f nginx-fargate.yaml
eksctl delete cluster --name my-fargate-cluster --region us-east-1
Use code with caution.
