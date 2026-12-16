# A Test Machine on Each End

## S001 — TITLE

A network with nothing in it can't prove anything. Lab eighty-four puts one Linux VM on each end of the hub-and-spoke shape — private IPs only — so the peering in lab eighty-five has something to carry and something to ping.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: One full stack per side. Two: Private IPs only. Three: Dynamic means Azure assigns. Four: Outputs become test targets.

## S003 — CONCEPTWhere this lab fits

Lab eighty-three built two isolated VNets in two regions. Peering is invisible until something lives inside the networks — 'connected' only means something if there's a machine to ping. So this lab pushes the same two-sided shape one step further: a complete stack per side, resource group through Linux VM, with private addresses only. When lab eighty-five peers two VNets, machines like these are what prove it worked.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 84-vnet-peering-machines under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/84-vnet-peering-machines-resource-flow.svg]
The root declares one sensitive variable — the SSH key — then builds two complete, separate stacks. The hub stack in eastus: resource group, a VNet on 10.22, one subnet, and a NIC with a dynamic private IP. The spoke stack in westus2: the identical shape on 10.23 — nothing shared between the two sides. One Ubuntu VM on each end, wired through their NICs, no public IPs anywhere — and those two private addresses are exactly what lab eighty-five's peering will make reachable to each other.

## S006 — CODE
[main.tf lines 1-39]
The SSH key variable — sensitive, so it never prints — and the header's promise: after peering, the hub VM pings the spoke VM's private IP. The hub's resource group and VNet — 10.22.0.0/16, eastus. Subnet snet-hub, then the NIC — its ip_configuration takes a Dynamic private address, and no public IP is attached anywhere.

## S007 — CODE
[main.tf lines 40-62]
The hub VM: a B1s Ubuntu machine wired to its NIC through network_interface_ids — no public IP, so you'd reach it via Bastion. Admin access by SSH key from the root variable, a standard SSD OS disk, and the Canonical 22.04 LTS image.

## S008 — CODE
[main.tf lines 64-91]
The spoke side repeats the shape from scratch — its own resource group, its own VNet on 10.23.0.0/16, in westus2. Snet-spoke, and the spoke NIC — Dynamic private IP again, the future ping target.

## S009 — CODE
[main.tf lines 92-118]
The spoke VM — the same Ubuntu shape, referencing its OWN stack's NIC and the same root SSH key. And the two private IPs as outputs — hub_private_ip and spoke_private_ip, the numbers you ping across once lab eighty-five peers the VNets.

## S010 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 10 to add.

## S011 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: No public IP, no SSH from your laptop both VMs are private-only — you can't reach them from outside Azure. In a real deployment you enter through Azure Bastion or another jump box, never by adding a public IP. Two: Pinging before the peering exists these two machines sit in different VNets with no wire between them — private IPs don't route across VNets yet. Lab eighty-five is what connects them. Three: Copying the hub block without renaming the spoke stack must reference spoke resources — a copied block still pointing at azurerm_subnet.hub quietly puts the spoke VM in the HUB's subnet.

## S012 — RECAP

Quick recap — One: One full stack per side — RG, VNet, subnet, NIC, VM, twice. Two: Both NICs are private-only with Dynamic allocation. Three: Each VM wires in through network_interface_ids. Four: Outputs expose both private IPs as the ping targets. Five: Still two separate VNets — the wire comes in lab eighty-five.

## S013 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S014 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
