AWS Elastic Load Balancing (ELB) automatically distributes incoming application traffic across multiple targets—such as EC2 instances, containers (EKS/ECS), IP addresses, and AWS Lambda functions—across one or more Availability Zones (AZs) to ensure high availability, fault tolerance, and automatic scaling.

1. Core Architecture & Components

Every modern AWS load balancer (ALB, NLB, GWLB) operates using three primary building blocks
1. Load Balancer: The single point of contact for clients. It can be Internet-facing (public DNS name, placed in public subnets, routes internet traffic) or Internal (private DNS name, placed in private subnets, routes internal VPC traffic).
2. Listeners: Processes that check for incoming connection requests using a configured protocol and port (e.g., HTTPS:443 or TCP:80). A load balancer can have up to 50 listeners.
3. Rules & Target Groups:
	• Listener Rules define conditions (path, host, headers) and actions (forward, redirect, return fixed response).
	• Target Groups route requests to registered backend targets (Instances, IPs, Lambda functions, or another ALB) and continuously run Health Checks so traffic is only sent to healthy endpoints. 

2. The Four Types of AWS Load Balancers


A. Application Load Balancer (ALB) — Layer 7 (HTTP/HTTPS/gRPC)

ALB operates at the Application Layer (OSI Layer 7). It terminates the client connection, inspects the full HTTP/HTTPS request content, and makes intelligent routing decisions.
• Supported Protocols: HTTP/1.1, HTTP/2, HTTPS, WebSockets, and gRPC. 
• Supported Targets: EC2 Instances, IP addresses (EKS/ECS pods), AWS Lambda functions.
• Key Capabilities:
	• Advanced Content Routing: Route based on URL path (/api/* vs /orders/*), hostname (https://example.com vs https://example.com), HTTP headers, query strings, HTTP methods, or source IP CIDR.
	• SSL/TLS Termination & SNI: Offloads decryption using AWS Certificate Manager (ACM) and supports Server Name Indication (SNI) to host multiple SSL certificates for different domains on a single HTTPS listener.
	• Built-in Authentication: Authenticate users directly at the load balancer using Amazon Cognito or OIDC identity providers before traffic ever hits your backend.
	• AWS WAF Integration: Attach AWS Web Application Firewall rules directly to block SQL injection, XSS, and DDoS attacks.
• Best Use Cases: Microservices, REST/GraphQL APIs, Kubernetes (EKS) Ingress, web applications, and serverless Lambda backends.

B. Network Load Balancer (NLB) — Layer 4 (TCP/UDP/TLS)

NLB operates at the Transport Layer (OSI Layer 4). It forwards packets at ultra-high speed without inspecting HTTP headers.
• Supported Protocols: TCP, UDP, TLS.
• Supported Targets: EC2 Instances, IP addresses, and Application Load Balancers (ALBs).
• Key Capabilities:
	• Extreme Throughput & Ultra-Low Latency: Handles millions of requests per second and sudden volatile traffic spikes without needing pre-warming.
	• Static IP Addresses: Provides one static IP per Availability Zone (and lets you attach your own Elastic IPs)—critical when clients or partners require firewall IP allowlisting.
	• Source IP Preservation: Preserves the client's original source IP address natively without needing X-Forwarded-For headers.
	• AWS PrivateLink: Powers VPC Endpoint Services so you can expose internal services privately to other VPCs or AWS accounts. 
• Best Use Cases: Real-time gaming, IoT/MQTT, financial trading platforms, non-HTTP TCP/UDP workloads, and workloads requiring static Elastic IPs.

C. Gateway Load Balancer (GWLB) — Layer 3 Gateway + Layer 4

GWLB operates at OSI Layer 3 (Network Layer) and is purpose-built for deploying, scaling, and managing fleets of third-party virtual network appliances. 
• How it Works: It acts as a transparent bump-in-the-wire. Traffic enters via a Gateway Load Balancer Endpoint (GWLBE), gets encapsulated using the GENEVE protocol (UDP port 6081), and is sent to virtual appliances (firewalls, Intrusion Detection/Prevention Systems, deep packet inspection) before returning to the destination subnet.
• Best Use Cases: Palo Alto, Fortinet, or Cisco virtual firewalls inspecting all ingress/egress VPC traffic transparently. 
D. Classic Load Balancer (CLB) — Legacy (Previous Generation)

CLB is AWS's original Layer 4/7 load balancer. It lacks path/host routing, SNI, WebSockets, and Lambda targets, and AWS recommends migrating all workloads to ALB or NLB.
3. Side-by-Side Comparison


Feature	Application Load Balancer (ALB)	Network Load Balancer (NLB)	Gateway Load Balancer (GWLB)
OSI Layer	Layer 7 (Application)	Layer 4 (Transport)	Layer 3 (Network)
Protocols	HTTP, HTTPS, HTTP/2, gRPC, WebSockets	TCP, UDP, TLS	IP (GENEVE on port 6081)
Target Types	Instance, IP, Lambda	Instance, IP, ALB	Instance, IP
Routing Algorithm	Round Robin or Least Outstanding Requests	Flow Hash (protocol, src/dst IP & port, TCP seq)	5-Tuple Flow Hash (for session stickiness)
Static / Elastic IP	No (Dynamic IPs; changes as it scales)	Yes (1 static/Elastic IP per AZ)	No (Uses VPC Route Table + GWLBE)
AWS WAF Support	Yes	No (Put WAF on an ALB behind NLB)	No
Cross-Zone LB Default	Always Enabled (free)	Disabled by default (can enable; data transfer fees apply)	Disabled by default


4. Critical Deep-Dive Concepts


1. Target Types: Instance Mode vs. IP Mode

• Instance Mode: Traffic arrives at the load balancer and is routed to the EC2 instance's primary private IP on a high NodePort (e.g., 30000–32767), requiring an extra network hop (kube-proxy/iptables) to reach a container.
• IP Mode (Best Practice for EKS/ECS): Traffic routes directly from the load balancer to the container/pod's actual VPC IP address—eliminating the extra hop, lowering latency, and supporting AWS Fargate.

2. Cross-Zone Load Balancing

• Enabled: Each load balancer node distributes traffic evenly across all registered targets in all enabled Availability Zones (great when one AZ has fewer instances than another).
• Disabled: Each load balancer node only sends traffic to targets within its own Availability Zone, enforcing strict zonal isolation and avoiding inter-AZ data transfer charges.

3. Sticky Sessions (Session Affinity)

For stateful applications that store session data locally on a server, ALB supports Sticky Sessions using cookies (AWSALB duration-based cookies or application-generated cookies) so subsequent requests from the same user land on the same backend target.

4. Connection Draining (Deregistration Delay)

When you scale down or deploy new code, ELB stops sending new requests to the deregistering target immediately, while allowing in-flight requests up to the configured deregistration_delay (default 300 seconds, often tuned to 15–30 seconds for fast microservices) to finish cleanly before closing connections. 

5. Security & Headers

• X-Forwarded Headers (ALB): Because ALB terminates the client TCP connection and opens a new one to your backend, it injects X-Forwarded-For (real client IP), X-Forwarded-Proto (http or https), and X-Forwarded-Port headers so your backend knows who made the request.
• Security Groups: Both ALB and NLB support Security Groups to restrict inbound traffic (e.g., allowing port 443 from 0.0.0.0/0 on the ALB, and configuring your backend EC2/EKS Security Group to only accept traffic from the ALB's Security Group).

