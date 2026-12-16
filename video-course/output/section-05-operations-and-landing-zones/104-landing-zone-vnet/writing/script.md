# Hub and Spoke: The Zone Network

## S001 — TITLE

Lab one hundred four gives the foundation a network: a hub VNet, two spoke VNets, and one-directional peerings that make the hub the router of the landing zone.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Hub and spoke is the landing-zone topology. Two: Peering is one resource per direction. Three: allow_forwarded_traffic makes the hub a router. Four: Address spaces must never overlap.

## S003 — CONCEPTWhere this lab fits

The foundation reserved a group for network, one for data, one for security. This episode fills the network slot with the classic landing-zone topology: a hub that would host firewalls and gateways, and two spokes that reach everything THROUGH it. The hub can route for the spokes because the peerings allow forwarded traffic. Once packets can move, the next question is who watches them — that's the logging layer, next episode.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 104-landing-zone-vnet under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/104-landing-zone-vnet-resource-flow.svg]
The topology lands in the network group — the slot the foundation reserved for it. The hub VNet at ten forty — in a real landing zone this hosts the firewall, the VPN gateway, the DNS resolvers every spoke depends on. Two peering objects, one per spoke — each one-directional, each allowing forwarded traffic so the hub can route. The spokes: data at ten forty-one, security at ten forty-two — disjoint ranges so nothing ever collides.

## S006 — CODE
[main.tf lines 5-18]
The network resource group — the topology's home, named to match the landing-zone convention. The hub VNet — ten forty dot zero — where shared services like firewalls and gateways would live. Its range must not overlap the spokes.

## S007 — CODE
[main.tf lines 20-34]
First spoke: the data network, ten forty-one — where the data-tier resources attach later in this arc. Second spoke: the security network, ten forty-two — the home for security tooling the arc adds later.

## S008 — CODE
[main.tf lines 36-61]
Peering is one-directional per resource: this object only lets the HUB see the data spoke. allow_virtual_network_access lets the two ranges talk; allow_forwarded_traffic accepts traffic the hub forwards from elsewhere — that's what makes a hub a router. The security spoke gets the same one-directional object, hub-to-sec. Full bidirectional peering would add spoke-to-hub objects too; this lab keeps it simple. Three ids come back out — hub and both spokes — so later layers attach services by ID.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 6 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Assuming peering is two-way each object is one direction — the spoke cannot see the hub until you add a second, reversed object. Full bidirectional peering is twice the resources. Two: Overlapping address spaces Azure validates peering ranges — a spoke whose range overlaps the hub cannot join the topology at all. Three: Renaming a VNet casually peerings reference the hub by name — a rename forces the peerings to follow, and any VNet name change is a replace.

## S011 — RECAP

Quick recap — One: Hub and spoke is the landing-zone network topology. Two: A peering resource is one-directional. Three: allow_forwarded_traffic lets the hub route for spokes. Four: Hub and spoke ranges must stay disjoint. Five: The hub would host shared services in a real zone.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
