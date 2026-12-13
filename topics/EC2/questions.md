How does SSM work for a newly created EC2 instance?

Strong Answer:

Most AWS-provided AMIs already have the SSM Agent pre-installed. During instance launch, I attach an IAM role containing the AmazonSSMManagedInstanceCore policy. When the instance boots, the SSM Agent starts automatically, obtains temporary credentials from the instance role, registers with Systems Manager, and becomes available for Session Manager access. If the AMI does not contain the SSM Agent, I can install it through user data scripts or include it in a golden AMI.
