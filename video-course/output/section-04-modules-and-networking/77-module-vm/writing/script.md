# One Module, a Whole Stack

## S001 — TITLE

Seven resources — resource group, virtual network, subnet, security group, public IP, network interface, and a Linux virtual machine — from one module block. Lab seventy-seven is the payoff of the section.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: A name prefix drives every resource name. Two: One block builds a whole environment. Three: Sensitive inputs pass through. Four: Optional inputs have defaults.

## S003 — CONCEPTWhere this lab fits

Labs seventy-three through seventy-six built one primitive at a time — a group, a network, a NIC, an NSG. This lab composes them into one opinionated stack module: it picks the VM size, the image, the SSH-open rule, so the call stays tiny. That's the layered-abstraction principle — small primitives underneath, one deliberate stack on top.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 77-module-vm under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/77-module-vm-resource-flow.svg]
The root declares one sensitive variable — the SSH public key — and nothing else. The stack call: a name prefix, a location, the key, the address ranges — and optionally tags and cloud-init. The prefix drives EVERY name — rg-modvm, vnet-modvm, subnet-modvm — seven resources, one convention. And the VM lands on top, with your key and the module's chosen Ubuntu image.

## S006 — CODE
[main.tf lines 23-41]
The root's only variable: the admin SSH key, sensitive — so it never prints in plan output. The call: name_prefix modvm, the key from the root variable, address ranges — plus tags, which are optional. Two outputs come back: the VM's public IP and its name.

## S007 — CODE
[../../modules/vm-stack/main.tf lines 57-78]
The naming convention, straight from the module: rg dash prefix. Every resource follows it — vnet, subnet, and the rest. One input, every name.

## S008 — CODE
[../../modules/vm-stack/main.tf lines 158-166]
The stack's outputs: the public IP you'd SSH to, and the VM's name — derived, not passed.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 7 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Prefix collisions the stack module creates its own resource group — two stacks with the same prefix and location fight over the same names. Two: Sensitive is not secret the SSH key passes through state in plain text — a module changes nothing about that. State stays guarded. Three: The forty-input trap this module is opinionated on purpose — B2s, Ubuntu, one subnet. A module that takes forty inputs to do anything isn't a primitive; it's a config file with extra steps.

## S011 — RECAP

Quick recap — One: One name prefix derives every resource name in the stack. Two: A single module block built seven resources. Three: Sensitive inputs pass through the root into the module. Four: Optional inputs — tags, custom_data — default out of the way. Five: Opinionated stack modules sit ON primitives, not instead of them.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
