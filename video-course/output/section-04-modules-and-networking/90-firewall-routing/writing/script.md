# User-Defined Routes: Aiming at the Firewall

## S001 — TITLE

A firewall nobody routes to inspects nothing. Lab ninety is the smallest lab in the series — two resources — and the keystone: a user-defined route that sends every destination, 0.0.0.0/0, to the firewall's private IP as its next hop.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Route tables override Azure's defaults. Two: 0.0.0.0/0 means every destination. Three: VirtualAppliance is the next hop type. Four: Association is what activates it.

## S003 — CONCEPTWhere this lab fits

The last episode ended with a deployed firewall and one valuable output: its private IP. This lab receives that IP as a variable — the handoff working exactly as designed — and writes the route that makes outbound traffic pass through the firewall at all. Deploy, then route, then rule: this is step two.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 90-firewall-routing under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/90-firewall-routing-resource-flow.svg]
The workload subnet's outbound traffic — before this lab it flows straight to the internet on Azure's default system routes. The route table: rt-fw. Associate it with a subnet by its id, and it takes over routing for everything leaving that subnet. Inside, one route: to-firewall, address prefix 0.0.0.0/0 — every destination there is. And the next hop is VirtualAppliance at the firewall's private IP — passed in as the variable. Once associated, outbound traffic goes through the firewall.

## S006 — CODE
[main.tf lines 7-13]
The variable: firewall_private_ip, a plain string. The last episode's output becomes this episode's input — the handoff of the series, working exactly as designed. And one resource group, rg-fw-routing. That's the entire setup — the route table is the lab.

## S007 — CODE
[main.tf lines 15-34]
The route table itself: rt-fw. A UDR — a user-defined route — is custom routing that overrides Azure's default system routes for every subnet it's associated with. Inside, one route: to-firewall. Address prefix 0.0.0.0/0 — every destination — next hop type VirtualAppliance, and the next hop IP is the variable from the last episode. Azure Firewall is the appliance. The output hands back the route table's id. Associate it with the workload subnet — through an azurerm_subnet_route_table_association resource or in the portal — and every packet leaving that subnet follows the route.

## S008 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 2 to add.

## S009 — TERMINAL

Here's the illustrative terraform output route_table_id output — the shape you'll see when you run it yourself. The line to notice is routeTables/rt-fw.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: The route table that guards nothing a route table with no subnet association changes zero traffic — creating it is only half the job. Two: A next hop IP that isn't the firewall VirtualAppliance means forward to this address — a typo in the variable value silently ships traffic to a dead address. Three: VirtualAppliance without an IP the VirtualAppliance hop type requires next_hop_in_ip_address — omit it and the plan fails validation. Four: Overriding more than you meant 0.0.0.0/0 catches every destination — scope your routes as wide as you need, and no wider.

## S011 — RECAP

Quick recap — One: A route table is user-defined routing — it overrides Azure's system routes. Two: The default route 0.0.0.0/0 sends every destination to the firewall. Three: next_hop_type VirtualAppliance plus next_hop_in_ip_address aim it. Four: The firewall's private IP arrives as a variable. Five: Association to a subnet is what turns the table on.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
