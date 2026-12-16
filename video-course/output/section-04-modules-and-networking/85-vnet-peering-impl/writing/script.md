# Peering: Two Resources, Both Directions

## S001 — TITLE

Here's the part about peering that surprises everyone: it's not one resource. Lab eighty-five wires two VNets together with a PAIR of peering resources — one per direction — and only when both exist do the networks talk.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Peering is a pair, not a resource. Two: Each direction names its home. Three: Traffic gates live on the peering. Four: Overlapping ranges can never peer.

## S003 — CONCEPTWhere this lab fits

Labs eighty-three and eighty-four built the two-sided shape — networks first, then machines to test with. This lab composes the idea and adds the missing piece: the wire itself. Azure models a peering as TWO one-way objects, each created on one VNet and pointing at the other's id — so the Terraform config needs both, and only when the second one lands does connectivity become bidirectional. Everything is rebuilt here as one self-contained config: one resource group, two fresh VNets, and the pair of peerings between them.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 85-vnet-peering-impl under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/85-vnet-peering-impl-resource-flow.svg]
One resource group in eastus holds the whole lab — peering works across groups too, but same-group keeps the example simple. Two independent VNets — hub on 10.24, spoke on 10.25. Non-overlapping ranges, ready to be wired. Direction one: a peering created ON the hub, pointing at the spoke's id — and allowing forwarded traffic, so the hub can route for the spoke. Direction two: created ON the spoke, pointing back at the hub. Only now, with BOTH resources in state, is traffic bidirectional.

## S006 — CODE
[main.tf lines 1-25]
The header is the lesson: peering is NOT one resource — you need both directions, and after both exist the VNets talk by private IP. One resource group — both VNets live here; the comment notes peering works across resource groups too. The hub VNet on 10.24.0.0/16 — — and the spoke on 10.25.0.0/16. Disjoint ranges: the precondition for any peering.

## S007 — CODE
[main.tf lines 27-36]
Direction one is created ON the hub — and its allow_forwarded_traffic accepts traffic forwarded from the spoke's VMs or an NVA. The resource itself: it lives on vnet-impl-hub — that's virtual_network_name — and points at the spoke's id as remote_virtual_network_id, with network access allowed.

## S008 — CODE
[main.tf lines 38-51]
Direction two mirrors it: created ON the spoke, remote_virtual_network_id pointing back at the hub — only after BOTH peerings exist is connectivity bidirectional. The outputs hand back both VNet ids — and the portal shows each peering's status right on the VNet blade.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 5 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Building only one direction one peering gives you one-way traffic — and a ping back needs the SECOND resource. Azure even flags the dangling one-way state in the portal. Two: Wrong home resource group the resource_group_name on a peering must be the group of the HOME VNet — the one in virtual_network_name — not the remote network's group. Three: Overlapping spaces at peering time if the two address spaces overlap, creation fails — the disjoint 10.24 and 10.25 ranges are a hard requirement, not a style choice.

## S011 — RECAP

Quick recap — One: Peering is TWO resources — one per direction. Two: Each names its home VNet and the remote VNet's id. Three: allow_virtual_network_access and allow_forwarded_traffic gate the crossing. Four: Only after BOTH exist is connectivity bidirectional. Five: Peering works across regions and resource groups alike.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
