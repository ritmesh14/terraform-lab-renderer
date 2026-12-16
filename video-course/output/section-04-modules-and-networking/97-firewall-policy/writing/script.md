# Firewall Rules Move into a Policy

## S001 — TITLE

Labs eighty-eight through ninety-two attached rules straight to the firewall resource. Lab ninety-seven moves every rule into a policy — a separate, versioned, reusable resource — and the firewall just points at it.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Rules move into a policy resource. Two: A rule collection group holds them. Three: DNAT still translates inbound SSH. Four: Policies are reusable.

## S003 — CONCEPTWhere this lab fits

The firewall arc of this section built the hub, the routes, the DNAT rule, the application rules — every rule written onto the firewall resource itself. The modern pattern flips ownership: the firewall holds no rules, a policy does, and the firewall references it with firewall_policy_id. That indirection is what makes policies shareable across firewalls and safe to evolve.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 97-firewall-policy under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/97-firewall-policy-resource-flow.svg]
A client on the internet SSHes to the firewall's public IP on port twenty-two. The firewall holds no rules of its own — it references the policy and processes whatever the policy says. The policy's rule collection group, priority one hundred, carries three collections: NAT, network, and application — the DNAT rule turns that public twenty-two into a private address. The translated address lands in the workload subnet — the same DNAT pattern from the earlier firewall labs, now declared one resource away.

## S006 — CODE
[main.tf lines 43-66]
The firewall's subnet must be named exactly AzureFirewallSubnet — Azure enforces the name, and it needs at least a slash twenty-six. The workload subnet is whose traffic the rules target — DNAT destination, egress source. And the public IP the NAT rule listens on.

## S007 — CODE
[main.tf lines 68-79]
The policy: a small standalone resource, Standard SKU, sitting in the resource group like any other. The rule collection group hangs off it — priority one hundred orders groups when a policy grows several.

## S008 — CODE
[main.tf lines 81-94]
First collection: NAT. Action Dnat — inbound translation, not filtering. The rule listens on the firewall's public IP, any source, port twenty-two, and translates it to the workload's private IP — var.workload_private_ip, default 172.26.0.70 — same port.

## S009 — CODE
[main.tf lines 96-128]
The network collection is layer-four filtering: the workload subnet may reach anything on UDP one twenty-three — NTP. The application collection works on FQDNs, with protocols as nested blocks this time — — and the destination FQDNs: ubuntu dot com for updates, github dot com. The workload can reach exactly these names and no others.

## S010 — CODE
[main.tf lines 131-145]
The firewall itself: AZFW_VNet SKU, Standard tier — and the line that makes this lab: firewall_policy_id. Every rule lives in the policy; the firewall resource has no rule blocks at all. Its IP configuration binds the required subnet and the public IP.

## S011 — CODE
[variables.tf lines 1-4]
The DNAT target is a variable with a default — the workload's private address, overridable without touching the policy.

## S012 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 8 to add.

## S013 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Renaming the firewall subnet anything but AzureFirewallSubnet and the firewall refuses to deploy — the name is part of Azure's contract, not a convention. Two: Expecting rules on the firewall once a policy is attached, the rules live only in the policy — the firewall block here has no rule collections of its own. Three: Clashing collection priorities the group and every collection carry priorities — duplicated numbers make rule evaluation order ambiguous.

## S014 — RECAP

Quick recap — One: Rules live in a firewall policy, not on the firewall. Two: A rule collection group holds NAT, network, and application collections. Three: DNAT translates public twenty-two to the workload's private address. Four: firewall_policy_id is the only link between firewall and policy. Five: One policy can serve many firewalls — rules are reusable.

## S015 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S016 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
