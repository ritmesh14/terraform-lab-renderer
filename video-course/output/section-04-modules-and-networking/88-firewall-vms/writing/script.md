# The Stage Before the Firewall

## S001 — TITLE

Lab eighty-eight starts a five-episode story about Azure Firewall. Before a firewall can exist, Azure demands a very specific stage: a hub VNet, a subnet whose NAME is literally AzureFirewallSubnet, and a workload VM with no public IP at all — the machine the firewall will spend the rest of the series protecting.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: A subnet name that is a hard requirement. Two: Two subnets, two different jobs. Three: A workload VM that is private by design. Four: Outputs that feed the whole series.

## S003 — CONCEPTWhere this lab fits

The section has built modules, load balancers, peering, and application gateways. Now it turns to controlled networking, told as one arc across five episodes. This lab is the foundation: nothing here inspects a single packet — but the reserved subnet and the private-only workload are exactly what Azure Firewall demands before it can be deployed, routed to, and opened up.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 88-firewall-vms under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/88-firewall-vms-resource-flow.svg]
Everything starts with one resource group and one hub virtual network — address space 10.28.0.0/16. Inside it, the first subnet is literally named AzureFirewallSubnet — /26, reserved for the firewall the next episode deploys. Nothing else may live in it. The second subnet is ordinary — snet-workload, 10.28.1.0/24 — home for the workload. And the workload VM lands there through its NIC — private IP only, no public address. That's the machine the firewall will protect.

## S006 — CODE
[main.tf lines 7-25]
The root variable is the SSH public key — sensitive, so it never prints in a plan. One resource group, rg-fw, in eastus — everything in this episode lives here. And the hub virtual network: vnet-hub-fw, address space 10.28.0.0/16. Two subnets are carved out of it next.

## S007 — CODE
[main.tf lines 27-43]
The first subnet is the one Azure dictates: it must be named exactly AzureFirewallSubnet, minimum /26 — 10.28.0.0/26 — and nothing else may live in it. The name is not a convention; it is the deployment requirement. The second subnet is ordinary: snet-workload, 10.28.1.0/24. This is where the workload VM lives.

## S008 — CODE
[main.tf lines 45-84]
The NIC lands in the workload subnet with a dynamic private IP and no public address — the VM will be reachable only through what later episodes put in front of it. The workload VM: a Standard_B1s Ubuntu machine, SSH key from the sensitive variable. It runs, it has a private IP, and it has no way in from the internet. And the outputs: the workload subnet id, the firewall subnet id, and the vnet id — the handoff the rest of the series consumes.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 6 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Renaming the firewall subnet Azure Firewall refuses to deploy unless the subnet is literally named AzureFirewallSubnet — fw-subnet or subnet-firewall fails at creation time. Two: Making the subnet too small the minimum is /26 — a /27 or smaller is rejected when the firewall arrives in the next episode. Three: Putting anything else in the reserved subnet Azure requires the firewall's subnet to hold the firewall and nothing else — a NIC or a VM there breaks the deployment. Four: Giving the workload VM a public IP the whole point is a private workload — a public address on the NIC bypasses the firewall story completely.

## S011 — RECAP

Quick recap — One: A hub VNet with a reserved AzureFirewallSubnet, /26 minimum. Two: A workload subnet and a private-IP Ubuntu VM. Three: The subnet name is a hard Azure requirement. Four: The VM's NIC has no public address. Five: Outputs export the subnet and vnet ids for the series.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
