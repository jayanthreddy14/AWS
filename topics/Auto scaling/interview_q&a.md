Here are the most commonly asked AWS Auto Scaling interview questions and answers, organized from core mechanics to advanced production scenarios.

Core Concepts & Policies

1. What is the difference between EC2 Auto Scaling, Application Auto Scaling, and AWS Auto Scaling?
• EC2 Auto Scaling: Manages fleet health and dynamically adds or removes EC2 instances inside an Auto Scaling Group (ASG).
• Application Auto Scaling: Scales non-EC2 AWS resources such as Amazon ECS services, DynamoDB read/write capacity, Aurora Read Replicas, ElastiCache clusters, and Lambda provisioned concurrency.
• AWS Auto Scaling (Scaling Plans): A centralized dashboard that discovers multiple scalable resources across your application stack and applies unified predictive and dynamic scaling strategies to them together.

2. What is the difference between Target Tracking, Step Scaling, and Predictive Scaling?
• Target Tracking: Acts like a thermostat—you define a target metric value (e.g., Average CPU = 60% or ALBRequestCountPerTarget = 1000), and AWS automatically calculates how many instances to add or remove to maintain that target.
• Step Scaling: Triggers tiered capacity changes based on how severely a CloudWatch alarm breaches a threshold (e.g., CPU > 70% adds 1 instance; CPU > 85% adds 3 instances). Unlike legacy Simple Scaling, Step Scaling does not wait for a cooldown period to respond to escalating spikes.
• Predictive Scaling: Uses machine learning on up to 14 days of historical CloudWatch data to forecast traffic 48 hours ahead and pre-provisions instances before predictable traffic surges arrive.

3. Why should you use Launch Templates instead of Launch Configurations?
• Launch Configurations are legacy, immutable (you must recreate them from scratch to change any setting), and only support a single EC2 instance type.
• Launch Templates support versioning, allow mixing multiple instance types and On-Demand + Spot Instances in the same ASG via Mixed Instances Policies, and support newer EC2 features like T2/T3 Unlimited, Nitro Enclaves, and Dedicated Hosts.

Health Checks, Lifecycle & Instance Management

4. Why is enabling ELB Health Checks important in an Auto Scaling Group?
• By default, an ASG only checks EC2 Status Checks (hypervisor and hardware health). If your web server crashes or deadlocks while the underlying Linux OS stays up, EC2 status checks remain green and the broken instance keeps receiving traffic.
• Enabling ELB Health Checks allows the ASG to monitor the Load Balancer's HTTP/TCP target group health checks—automatically terminating and replacing any instance whose application stops responding.

5. What is a Cooldown Period, and what is the Health Check Grace Period?
• Health Check Grace Period (Default 300s): Tells the ASG to wait after launching a new instance before checking its health status, giving your user-data scripts and application time to boot without being prematurely terminated.
• Cooldown Period (Default 300s): A pause after a Simple Scaling activity finishes before the ASG initiates another scaling action, preventing "flapping" (rapidly launching and terminating instances before the new capacity's impact shows up in metrics). (Target Tracking manages stabilization automatically and does not rely on manual cooldowns).

6. How does AWS decide which EC2 instance to terminate first during a scale-in event?
• Under the Default Termination Policy:
	1. AWS first identifies the Availability Zone with the most instances to keep AZ distribution balanced.
	2. Within that AZ, it checks for instances using the oldest Launch Template/Configuration version.
	3. If multiple instances share the same template, it selects the instance closest to the next billing hour (useful for per-hour licensed software) or terminates one at random.
• You can override this with custom policies (e.g., OldestInstance, NewestInstance, or AllocationStrategy).


7. What are Auto Scaling Lifecycle Hooks, and when would you use them?
• Lifecycle Hooks pause an instance during launch (Pending:Wait) or termination (Terminating:Wait) and send an event to Amazon EventBridge (triggering a Lambda function or SSM Automation).
• Use Cases:
	• Launch Hook: Pulling configuration files, registering the node with an external monitoring/service discovery tool, or warming caches before the instance enters InService and receives ELB traffic.
	• Termination Hook: Uploading final application logs to S3, draining background worker queues, or deregistering from a cluster cleanly before the EC2 instance is destroyed.

Advanced Scenarios & Troubleshooting

8. How do you deploy a new AMI or application update across an ASG with zero downtime?
• Use EC2 Auto Scaling Instance Refresh. When you update your Launch Template to a new AMI ID and trigger an Instance Refresh, AWS performs a rolling replacement of your instances in batches while respecting a configured Minimum Healthy Percentage (e.g., keeping at least 90% of desired capacity healthy and in service at all times) and waiting for ELB health checks + warmup timers on each batch before replacing the next.


9. How do Warm Pools improve scale-out performance?
• For applications that take 5–10 minutes to boot (due to large Docker images, Java warm-up, or heavy bootstrap scripts), standard scale-out is too slow for sudden spikes.
• Warm Pools maintain a buffer of pre-initialized EC2 instances in a Stopped (or Running) state where user-data scripts have already executed. During a traffic spike, the ASG simply starts a stopped instance and attaches it to the load balancer in seconds instead of minutes—while you only pay for EBS storage while instances are stopped.


10. An Auto Scaling Group failed to launch new instances during a traffic spike. How do you troubleshoot it?
1. Check ASG Activity History: Inspect the Activity tab in the EC2 Auto Scaling console for exact error messages.
2. Common Root Causes:
	• AWS Service Quotas: Reaching your regional On-Demand/Spot vCPU limit.
	• Subnet IP Exhaustion: The configured VPC subnets have zero available private IP addresses.
	• Insufficient Instance Capacity (InsufficientInstanceCapacity): AWS temporarily lacks capacity for a specific instance type in that AZ—fixed by using a Mixed Instances Policy across multiple instance families and AZs.
	• Invalid Launch Template / IAM Role: Deleted AMI, missing key pair, or deleted IAM instance profile.

    
11. How do you scale based on SQS queue depth?
• Because SQS queue length is not a built-in EC2 metric, you create a Target Tracking policy using a custom CloudWatch metric (or Metric Math) representing Backlog Per Instance (ApproximateNumberOfMessagesVisible / GroupInServiceInstances). As messages accumulate in the SQS queue, the ASG scales out worker instances proportionally, and scales back in to Min capacity once the queue drains.
