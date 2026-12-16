# A Module That Builds Blocks

## S001 — TITLE

Lab seventy-six passes a list of ports to a module — and the module builds one security rule per port. The caller never writes a rule block again.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: A list input drives dynamic blocks inside. Two: The module owns the whole NSG. Three: Association is encapsulated. Four: Opinionated beats generic.

## S003 — CONCEPTWhere this lab fits

Section two taught you dynamic blocks — one block per list element, generated at plan time. Lab seventy-six moves that power INSIDE a module and closes the door behind it: the caller states intent — these ports — and the module owns every mechanism. That's the encapsulation principle: the caller declares what, the module knows how.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 76-module-nsg under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/76-module-nsg-resource-flow.svg]
The root builds a network, then hands the nsg module a list of ports and a subnet id. Inside, a dynamic security_rule block iterates the list — one Allow rule per port. Three ports in, three rules out — each with its own priority and the port as its name. And the module associates the NSG with the subnet itself — the caller never touches associations.

## S006 — CODE
[main.tf lines 23-41]
The network module — same as before; it exists to provide the subnet. The nsg call: name, group, a list of allowed ports — and module.network.subnet_ids index zero, chaining exactly like lab seventy-five. The output is just the NSG's id.

## S007 — CODE
[../../modules/nsg/main.tf lines 1-79]
The contract: ports and a subnet in, NSG id out. The caller never writes a security_rule block. allowed_ports is a list of numbers — one entry per rule the module will build. The dynamic block: for_each turns the port list into a map, and each port becomes an Allow rule with priority one hundred plus its position. The association resource lives inside the module — the NSG is attached to the caller's subnet before Terraform ever returns.

## S008 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 5 to add.

## S009 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Ports as strings allowed_ports is list of number — twenty-two, not quote twenty-two quote. A string list fails the type check at plan time. Two: Priority collisions priorities are one hundred plus the list position — past a hundred ports they collide. Real modules accept a base priority input for exactly this. Three: Forgetting the subnet still comes from outside encapsulation has boundaries: the module owns rules and association, but the SUBNET choice stays with the caller.

## S010 — RECAP

Quick recap — One: A list input can drive dynamic blocks inside a module. Two: allowed_ports becomes one Allow rule per port. Three: The NSG-to-subnet association is encapsulated in the module. Four: The caller declares intent; the module owns mechanism. Five: Opinionated modules stay small — ports in, rules out.

## S011 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S012 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
