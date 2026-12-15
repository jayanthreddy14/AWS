Think of a zero-downtime EKS upgrade like replacing the engines on an airplane while it is still flying: you never shut down everything at once—you upgrade one piece at a time, keep backup capacity running, and shift traffic smoothly.
Here is the clearest, step-by-step mental model of why each step matters and how to do it safely.

The Core Idea: Why Does Downtime Happen During Upgrades?

Downtime usually happens for one of three reasons:
1. All pods of an app get killed at the same time when old servers are deleted.
2. Traffic gets sent to a pod that is shutting down (causing 502 Bad Gateway errors).
3. An app breaks because it uses an old Kubernetes setting that was removed in the new version.
To achieve zero downtime, we prevent all three before we start.

Step 1: Set Up Safety Nets (Before Upgrading)

Before changing any version numbers, make sure your applications can survive being moved from an old server to a new server:
1. Run at Least 2 Copies (Replicas) of Every App:
	• Never run replicas: 1 in production. If that single pod moves during an upgrade, your app goes offline.
2. Add a PodDisruptionBudget (PDB):
	• What it does: It tells Kubernetes, "Never shut down all copies of my app at once during maintenance."
	• Example: If you have 3 pods and set minAvailable: 2, Kubernetes will only move 1 pod at a time, leaving 2 online to serve users.
3. Add a Graceful Shutdown Delay (preStop hook):
	• What it does: When Kubernetes deletes a pod, the AWS Load Balancer takes a few seconds to stop sending traffic to it. Adding a sleep 10 hook keeps the pod alive for 10 extra seconds so active user requests finish cleanly instead of failing with a 502 error.
4. Check for Deprecated APIs:
	• Open EKS Upgrade Insights in the AWS Console (or run a free CLI tool called pluto). It scans your cluster and gives you a green/red checklist showing if any old YAML syntax will break in the new version.

Step 2: Upgrade in 3 Strict Layers (Top to Bottom)

You can only upgrade one minor version at a time (e.g., 1.31 → 1.32). Always follow this exact order:

Layer 1: The Control Plane (The "Brain")

• What you do: Click Upgrade in the AWS Console (or update cluster_version in Terraform).
• What happens: AWS upgrades the Kubernetes API server behind the scenes across multiple Availability Zones one by one.
• Downtime: None. Your existing servers and apps keep running normally while AWS updates the brain.

Layer 2: Core Add-ons (The "Plumbing")

• What you do: Update the essential system plugins to match the new Kubernetes version:
	1. Amazon VPC CNI (handles pod IP addresses)
	2. CoreDNS (handles internal DNS lookups)
	3. kube-proxy (handles service traffic routing)
	4. AWS Load Balancer Controller (manages your ALBs/NLBs)
• Downtime: None. These update one pod at a time automatically.

Layer 3: Worker Nodes (The "Servers" Running Your Apps)

This is where your actual application pods live. There are two clean ways to upgrade them without downtime:
• Method A: Rolling Update (Standard & Automated)
	1. Trigger the node group update in AWS.
	2. AWS launches one brand-new server with the updated Kubernetes version.
	3. AWS marks one old server as "do not schedule new pods here" (Cordoning).
	4. AWS safely moves the pods off the old server onto the new server, one by one, obeying your PodDisruptionBudget (Draining).
	5. Once the old server is empty, AWS deletes it and repeats the process for the next server.
• Method B: Blue-Green Node Group (Safest for Critical Production)
	1. Create a brand-new Node Group running the new Kubernetes version alongside your existing one.
	2. Mark the old servers as unschedulable (kubectl cordon).
	3. Slowly drain your applications onto the new servers at your own pace while watching your monitoring dashboards.
	4. Once all apps are healthy on the new servers, delete the old Node Group. (If anything goes wrong midway, you can uncordon the old servers immediately!)

Quick Summary Checklist

• Before: replicas >= 2 + PodDisruptionBudget + sleep 10 preStop hook + check Upgrade Insights.
• During: Upgrade Control Plane → Add-ons → Worker Nodes (one minor version at a time).
• After: Run kubectl get nodes and kubectl get pods -A to verify all servers are on the new version and all pods are Running.

