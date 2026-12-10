# Lab 68 — App Service VNet Integration

## S001 — TITLE

Welcome back. Your databases are moving private — no public access, no firewall exceptions. But your web app still has to reach them. The answer is VNet integration: a subnet delegated to App Service, and the app joined to it. This is Lab sixty eight.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: a subnet DELEGATED to Microsoft.Web/serverFarms is required. Two: vnet_route_all_enabled sends ALL app traffic through the VNet. Three: VNet integration needs an S1+ plan — B1 is too small. Four: 10.253.0.0/16 = 65,536 private addresses carved into subnets.

## S003 — CONCEPTWhere this lab fits

The networking you built in section one meets the apps you built in section three. When the database chapter goes private, this lab is the road the app takes.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 68-web-app-vnet-integration under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/68-web-app-vnet-integration-resource-flow.svg]
Here's how the pieces connect. A virtual network in the resource group — your private address space. A subnet inside it, DELEGATED to App Service — Microsoft.Web slash serverFarms. This is the handshake Azure requires. The app joins the subnet through virtual network subnet I D — and rides the S one plan. One subnet, one join, private reach. Now the code.

## S006 — CODE
[terraform.tf lines 1-23]
Tooling pins — azurerm and random, empty features block.

## S007 — CODE
[main.tf lines 1-13]
The stateful suffix — app names are globally unique.

## S008 — CODE
[main.tf lines 15-19]
The resource group.

## S009 — CODE
[main.tf lines 21-28]
The virtual network — ten dot two fifty-three dot zero dot zero slash sixteen. Sixty-five thousand five hundred thirty-six private addresses, carved into subnets below.

## S010 — CODE
[main.tf lines 30-44]
A subnet — ten dot two fifty-three dot one dot zero slash twenty-six inside the VNet. And the delegation block — the part everyone misses. This subnet is DELEGATED to Microsoft.Web slash serverFarms, with the action that lets App Service join it. Without this, the integration fails.

## S011 — CODE
[main.tf lines 46-55]
The service plan — and here's the tier lesson: S one, not B one. Regional VNet integration needs Standard or above; the B one plan you've used all section is too small for this feature.

## S012 — CODE
[main.tf lines 57-73]
The web app — name, region, group, plan. And the join: virtual network subnet I D points at the delegated subnet. The app can now reach private resources inside the VNet. vnet route all enabled — inside site config — sends ALL outbound traffic through the VNet, not just traffic to known private ranges. It's the difference between 'some' and 'all'.

## S013 — CODE
[main.tf lines 75-77]
One output — the app's live URL.

## S014 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 6 to add.

## S015 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: No delegation, no integration. The Microsoft.Web slash serverFarms delegation is the required handshake — Azure rejects the join without it. Two: B one can't do this. VNet integration is Standard-or-above — the first feature this section that outgrew the B one plan. Three: Route all changes your egress. All traffic — including public internet calls — now flows through the subnet. Some APIs may need routes or NSG rules to keep working. Four: The address space is yours to design. Ten dot two fifty-three dot zero slash sixteen here — pick a range that doesn't collide with other networks you'll peer later.

## S016 — RECAP

Quick recap — One: a delegated subnet is required for App Service VNet integration. Two: virtual_network_subnet_id joins the app to it. Three: vnet_route_all_enabled routes ALL traffic. Four: Standard+ (S1) — B1 is too small. Five: your app can now reach private databases.

## S017 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S018 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
