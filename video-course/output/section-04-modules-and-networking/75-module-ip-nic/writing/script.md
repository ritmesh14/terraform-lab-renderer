# Chaining Modules Together

## S001 — TITLE

The subnet this NIC lands in doesn't exist in the root config at all — it's produced by another module. Lab seventy-five chains modules: one module's output becomes the next module's input.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Module output feeds module input. Two: Modules can consume instead of create. Three: A reference is an implicit dependency. Four: Composable primitives stack.

## S003 — CONCEPTWhere this lab fits

Lab seventy-four built a network inside a module. Now we USE it from a second module. This is the layering principle in action: the network module knows subnets; the NIC module knows NICs; the root config just wires output to input. Each module stays small and testable — that's what composable means.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 75-module-ip-nic under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/75-module-ip-nic-resource-flow.svg]
The root calls two modules — and contains no resources of its own. The network module returns its subnet ids as a list. The wiring: subnet_ids index zero flows into the nic module's subnet_id input — output to input, module to module. The nic module creates the public IP and the NIC inside that subnet.

## S006 — CODE
[main.tf lines 23-43]
The network module — the same call as lab seventy-four, returning subnet ids. The nic module consumes the result — subnet_id IS module dot network dot subnet_ids index zero. That single line is the chain. And the root reads the nic module's outputs the same way.

## S007 — CODE
[../../modules/ip-nic/main.tf lines 1-73]
The contract on line three says it out loud: inputs in, nic id and public IP out — and the module does NOT create the subnet. The subnet arrives as a plain required input — a module that consumes a resource takes its id, never rebuilds it. The NIC's ip_configuration wires that var.subnet_id into the subnet the OTHER module built — plus the public IP this module creates. Two outputs: the NIC's id, and the public address Azure assigns at apply time.

## S008 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 5 to add.

## S009 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Resource group name as a literal resource_group_name is typed as rg-vnet-modip — a string the network module derived. A typo means the NIC lands in a different group, or nowhere. Two: Trusting list order subnet_ids index zero works here — but a for-expression over a map orders by key. Rename your subnets and the index shifts. Three: Adding depends_on for the chain the module reference already creates the dependency — wiring output to input orders the chain for free.

## S010 — RECAP

Quick recap — One: One module's output becomes another module's input. Two: The ip-nic module consumes a subnet id instead of creating one. Three: A reference between modules is an implicit dependency. Four: The root config wires; the modules specialize. Five: Composable primitives chain into bigger systems.

## S011 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S012 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
