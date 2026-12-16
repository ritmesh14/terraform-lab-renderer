# Two VNets, Two Regions, No Wire Yet

## S001 — TITLE

Two virtual networks, two regions, zero wires between them. Lab eighty-three is the setup half of peering: build both ends first, because the peering resource you'll write in lab eighty-five has to reference them both.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Peering needs both ends to exist. Two: Address spaces must not overlap. Three: A VNet is regional. Four: Outputs are the hand-off.

## S003 — CONCEPTWhere this lab fits

Labs seventy-three through eighty-two closed out the module half of this section. The rest of section four is a networking arc that ends at Layer 7, and it starts here with the classic hub-and-spoke shape: TWO virtual networks, deliberately isolated, in two different regions. Before you can peer networks, both networks have to exist — and their ranges have to stay disjoint. The next lab puts a test machine on each end of a shape like this; the one after that draws the wire.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 83-vnet-peering-setup under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/83-vnet-peering-setup-resource-flow.svg]
One root config, six resources, two regions — and no modules this time, just the raw building blocks. The hub side: a resource group in eastus, a VNet on 10.20, and one subnet inside it. The spoke side: the same shape in westus2, on 10.21 — completely independent of the hub. And both VNet ids flow out as outputs — the exact handles a later peering, like lab eighty-five's, needs to grab.

## S006 — CODE
[main.tf lines 1-27]
The header says it out loud: two VNets, one per region, no peering yet — and lab eighty-five is the one that will peer them. Two resource groups — the hub lives in eastus, the spoke in westus2. The hub VNet: 10.20.0.0/16 — one /16 per network, placed by the resource group's location. And its subnet — snet-hub, a /24 carved out of that space.

## S007 — CODE
[main.tf lines 29-46]
The spoke VNet mirrors the hub: same shape, different region, different range — 10.21.0.0/16. Its subnet, snet-spoke, on 10.21.1.0/24. And the outputs hand both VNet ids back — the comment names the consumers: lab eighty-five's peering, or a shared remote state read.

## S008 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 6 to add.

## S009 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Overlapping address spaces two VNets with overlapping ranges can never be peered — Azure rejects the pairing. Here they're disjoint by design: 10.20 and 10.21. Two: Expecting peering in this lab there is no azurerm_virtual_network_peering resource here — the wire is lab eighty-five's job. This lab exists so that config has two real VNets to point at. Three: Ignoring the outputs hub_id and spoke_id are the whole point of the hand-off — a peering references VNet ids, and these are the two it will name.

## S010 — RECAP

Quick recap — One: Two VNets in two regions — hub eastus, spoke westus2. Two: 10.20.0.0/16 and 10.21.0.0/16 are disjoint by design. Three: Each VNet carries one subnet — snet-hub and snet-spoke. Four: Outputs hub_id and spoke_id hand the ids to the next lab. Five: No peering yet — the wire comes in lab eighty-five.

## S011 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S012 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
