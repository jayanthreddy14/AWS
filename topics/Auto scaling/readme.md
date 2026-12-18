AWS Auto Scaling automatically monitors your applications and adjusts compute and service capacity to maintain steady, predictable performance at the lowest possible cost. [1] (https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
In AWS, auto scaling is divided into three distinct capabilities: [1] (https://aws.amazon.com/autoscaling/faqs/)
1. Amazon EC2 Auto Scaling: Focuses strictly on maintaining fleet health and scaling EC2 instances inside Auto Scaling Groups (ASGs).
2. Application Auto Scaling: Scales non-EC2 resources like Amazon ECS services, DynamoDB read/write throughput, Aurora Read Replicas, ElastiCache clusters, and Lambda provisioned concurrency.
3. AWS Auto Scaling (Scaling Plans): A unified control plane that discovers multiple scalable resources across your application stack (EC2, ECS, DynamoDB, Aurora) and manages them together using predictive and dynamic scaling strategies. 

1. Core Components of Amazon EC2 Auto Scaling

To run EC2 Auto Scaling, you configure three fundamental components:
1. Launch Template (Recommended over legacy Launch Configurations):
	• Defines what EC2 instance to launch—including the AMI ID, instance type(s), key pair, Security Groups, IAM instance profile, EBS volume settings, and user-data bootstrap scripts.
	• Supports versioning and Mixed Instances Policies, allowing a single ASG to combine multiple instance families (e.g., m6i.large, m5.large) and purchase options (On-Demand + Spot Instances). 
2. Auto Scaling Group (ASG):
	• Defines where and how many instances run across your VPC subnets/Availability Zones.
	• Minimum Capacity (Min): The floor below which the ASG will never scale in.
	• Desired Capacity (Desired): The current target number of instances the ASG actively maintains.
	• Maximum Capacity (Max): The ceiling above which the ASG will never scale out.
	• Cross-AZ Balancing: Automatically distributes instances evenly across all configured Availability Zones. [1] 
3. Health Checks:
	• EC2 Status Checks (Default): Monitors underlying hardware and hypervisor status.
	• ELB Health Checks (Recommended): Integrates with an Application or Network Load Balancer. If an instance fails target group HTTP/TCP health checks (e.g., the web server crashed even though the OS is running), the ASG automatically terminates and replaces the unhealthy instance. 

2. Types of Scaling Policies

You can trigger scaling actions in five ways depending on your traffic patterns: 

Policy Type	How It Works	Best Use Case
Target Tracking (Recommended)	Works like a thermostat: you pick a metric (e.g., Average CPU = 60% or ALB Request Count per Target = 1000) and AWS automatically adds/removes capacity to hold that target.	Steady web applications and microservices where utilization directly reflects load.
Step Scaling	Triggers tiered adjustments based on how far a CloudWatch alarm breaches a threshold (e.g., CPU > 70% add 1 instance; CPU > 85% add 3 instances).	Spiky workloads requiring aggressive scale-out steps during sudden surges.
Simple Scaling	Executes a single static adjustment after a CloudWatch alarm triggers and waits for a mandatory Cooldown Period (default 300s) before acting again.	Legacy setups (largely replaced by Step and Target Tracking scaling).
Scheduled Scaling	Scales capacity up or down at exact dates/times using cron expressions (e.g., scale out every weekday at 8:30 AM, scale in at 7:00 PM).	Predictable business-hour traffic, batch jobs, or scheduled marketing sales.
Predictive Scaling	Uses machine learning on up to 14 days of historical CloudWatch metrics to forecast traffic 48 hours ahead and pre-warm instances before the spike arrives.	Cyclical daily/weekly traffic patterns where instances take several minutes to boot.


3. Advanced Production Features

• Lifecycle Hooks: Pause an instance during launch (Pending:Wait) or termination (Terminating:Wait) to run custom automation via EventBridge/Lambda—such as installing software before traffic arrives, or uploading logs and draining active jobs before shutdown.
• Warm Pools: Keeps a pool of pre-initialized, stopped (or running) EC2 instances ready to be placed into service within seconds—drastically reducing scale-out latency for applications with heavy boot/initialization times.
• Instance Refresh: Performs automated, zero-downtime rolling replacements of all instances in an ASG whenever you update the Launch Template (e.g., rolling out a new AMI or security patch), respecting a configured Minimum Healthy Percentage.
• Spot Instance Capacity Rebalancing: Proactively launches a replacement Spot Instance as soon as AWS detects an elevated risk of Spot interruption—before the interruption notice even arrives.
• Termination Policies: Controls which instance is deleted first during a scale-in event (by default, AWS balances across AZs first, then terminates the instance with the oldest Launch Template/Configuration).
• Instance Scale-In Protection: Prevents the ASG from terminating specific instances that are currently processing critical, non-interruptible background work. 

4. Pricing

• AWS Auto Scaling, EC2 Auto Scaling, and Application Auto Scaling are completely free.
• You pay only for the underlying AWS resources launched (EC2 instances, EBS volumes, ELB capacity) and any custom Amazon CloudWatch alarms or detailed 1-minute monitoring metrics you enable. 

