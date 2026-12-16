# Deploying Azure Firewall Itself

## S001 — TITLE

Lab eighty-nine deploys the firewall: one managed, stateful resource — a SKU that says where it sits, an ip_configuration that pairs the reserved subnet with a public IP, and a private address that the next episode turns into the next hop for everything.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: The firewall is one managed resource. Two: ip_configuration pairs subnet with public IP. Three: The private IP is the prize. Four: Deployed is not protected.

## S003 — CONCEPTWhere this lab fits

The last episode reserved the subnet; this one fills it. Azure Firewall is a platform service, so the Terraform is small — but every attribute teaches something: the SKU pair, the ip_configuration block, and the private IP that only exists after apply. Keep the arc in mind: deploy now, route next, then open doors with rules.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 89-firewall-deploy under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/89-firewall-deploy-resource-flow.svg]
The hub VNet carries the subnet you reserved last episode — named AzureFirewallSubnet, /26, in its own resource group. A Standard public IP gives the firewall its public face — inbound traffic and SNAT'd egress both use it. The firewall itself: sku AZFW_VNet, Standard tier — one ip_configuration block pairs subnet and public IP, and Azure assigns the private address inside the subnet. That private IP is the output the routing lab points its default route at — the handoff of the series.

## S006 — CODE
[main.tf lines 8-29]
The hub VNet again — vnet-hub-fw-deploy, 10.29.0.0/16 — in its own resource group, rg-fw-deploy. And the reserved subnet: AzureFirewallSubnet at /26. Same shape as the foundation episode — the name requirement is unchanged.

## S007 — CODE
[main.tf lines 31-38]
A Standard public IP, static allocation — the firewall's public face. Inbound traffic and SNAT'd egress both leave through this address.

## S008 — CODE
[main.tf lines 40-61]
The firewall itself: fw-app1-hub, sku_name AZFW_VNet — meaning it deploys inside this VNet — and sku_tier Standard, which unlocks NAT, network, and application rules. One ip_configuration block pairs the reserved subnet with the public IP. Azure picks the firewall's private address inside that subnet. The private IP is only known after apply, so the output reads it through ip_configuration index zero — and firewall_id comes back too. That private IP is what the routing lab aims at.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 5 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Wrong sku_name AZFW_VNet means the firewall is deployed inside your own virtual network; AZFW_Hub belongs to the Virtual WAN hub — mixing them up targets a topology you don't have. Two: Reaching for the Basic tier Standard is required for the FQDN rules later in the series — Basic looks cheaper but cannot do what's coming. Three: Reading the private IP the wrong way the private address exists only after apply — ip_configuration[0].private_ip_address is how the output reads it, and it's the exact value the next lab needs. Four: Expecting rules out of the box a deployed firewall with no rules and no routes passes nothing — deployment and enforcement are separate steps.

## S011 — RECAP

Quick recap — One: The firewall is one managed resource — AZFW_VNet, Standard. Two: ip_configuration pairs the AzureFirewallSubnet with a public IP. Three: Azure assigns the firewall's private IP inside the subnet. Four: firewall_private_ip is the output the routing lab consumes. Five: No rules ship here — the next episodes add routing and rules.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
