1.How does SSM work for a newly created EC2 instance?

Strong Answer:

Most AWS-provided AMIs already have the SSM Agent pre-installed. During instance launch, I attach an IAM role containing the AmazonSSMManagedInstanceCore policy. When the instance boots, the SSM Agent starts automatically, obtains temporary credentials from the instance role, registers with Systems Manager, and becomes available for Session Manager access. If the AMI does not contain the SSM Agent, I can install it through user data scripts or include it in a golden AMI.


2.Can SSM work without the SSM Agent?

Answer:

No. Session Manager relies on the amazon-ssm-agent running on the instance. The agent establishes communication with the AWS Systems Manager service. Even if the IAM role and network configuration are correct, Session Manager cannot start a session if the SSM Agent is not installed or running.

A good way to remember it is:

SSH Login → Needs sshd
 
SSM Login → Needs amazon-ssm-agent

The agent for SSM serves a role similar to what sshd serves for SSH access.

3."Can I connect to a private EC2 instance without a public IP, bastion host, or SSH key?"

Strong Answer:

Yes. By using AWS Systems Manager Session Manager. The EC2 instance must have the SSM Agent installed, an IAM role with the AmazonSSMManagedInstanceCore policy attached, and connectivity to Systems Manager endpoints. Once configured, I can securely access the private instance through the AWS Console or AWS CLI without opening port 22 or managing SSH key pairs.

AWS SSO
   ↓
IAM Permissions
   ↓
SSM Session Manager
   ↓
Private EC2

4.How do you attach an IAM role to an existing EC2 instance?
Strong Answer

First, I create an IAM role with the required permissions and choose EC2 as the trusted entity. Then I go to the EC2 console, select the instance, choose Actions → Security → Modify IAM Role, and attach the role. Once attached, the instance automatically receives temporary credentials through the Instance Metadata Service and can securely access AWS services without storing access keys.

5. What happens if an EC2 instance has no IAM Role attached?

Strong Answer:

By default, the EC2 instance will not have permissions to call AWS APIs. AWS IAM follows an implicit deny model, meaning access is denied unless explicitly granted. The instance can only access AWS services if credentials are provided through an IAM role or manually configured access keys. In production environments, IAM roles are preferred because they provide temporary credentials and eliminate the need to store access keys on the server.
