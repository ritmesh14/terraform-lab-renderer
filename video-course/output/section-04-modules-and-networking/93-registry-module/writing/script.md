# Calling a Module from the Registry

## S001 — TITLE

Every module so far lived in this repository's modules folder. Lab ninety-three goes outside: one module block pulls a whole virtual network from the public Terraform Registry — pin a version, run init, and someone else's maintained module becomes your infrastructure.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: A registry source is an address, not a path. Two: version pins the exact release. Three: init downloads the module. Four: The module's docs are the contract.

## S003 — CONCEPTWhere this lab fits

Labs seventy-three through seventy-eight pointed source at modules-slash-vnet, modules-slash-vm-stack — folders you could open and read. The Registry is the same call with a source you trust instead of a path you own: the author maintains the code, Terraform downloads it at init, and your only commitment is the version you pin. The composable-primitives principle doesn't change — you just stopped writing the primitive yourself.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 93-registry-module under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/93-registry-module-resource-flow.svg]
The root config holds one module block — the same shape as every local module call this section. But source is a registry address — namespace slash name slash provider — with version 5.2.0 pinned, and init downloads the code from registry.terraform.io. Apply builds what the module declares: a virtual network inside the resource group you named — and note the name, acctvnet, is the module's own default, because this lab doesn't pass vnet_name. And two subnets — the use_for_each input tells the module to build them with for_each, one per name and prefix, with the ids flowing back through its outputs.

## S006 — CODE
[main.tf lines 13-27]
The module block looks exactly like a local call — only source is different: no path, no https URL, just namespace slash name slash provider. Version pins the exact release — five dot two dot zero. Without it, the next init grabs whatever the author published last, and a major upgrade can break your plan overnight. The inputs are the module's documented variables: the resource group it builds inside, the address space, two paired lists for the subnets — and use_for_each, this module's switch for building subnets with for_each instead of count. Tags pass straight through, like any module input.

## S007 — CODE
[main.tf lines 29-32]
Back in the root, the outputs read the module's results — and the comment is the lesson: the module's subnet output is named vnet_subnets, not subnet_ids. Registry modules name their outputs whatever the author chose. So the root wraps them in its own outputs — vnet_id straight through, and subnet_ids aliasing the module's vnet_subnets list.

## S008 — CODE
[terraform.tf lines 1-19]
The root still pins its own provider — azurerm tilde three seventy — because a registry module needs the provider declared and configured in the calling config too. And the provider block lives here as always — the module inherits this configuration when it builds your resources.

## S009 — TERMINAL

Here's the illustrative terraform init output — the shape you'll see when you run it yourself. The line to notice is Downloading registry.terraform.io/Azure/network/azurerm.

## S010 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 3 to add.

## S011 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Pointing source at a path or URL a ./ or ../ path stays local, and an https URL is a different source kind entirely — the registry shorthand is namespace slash name slash provider, nothing else. Two: Leaving version off without a pin the next init may pull a new major release whose inputs changed — your plan breaks with no change of yours. Three: Guessing input and output names use_for_each, vnet_subnets, resource_group_location — the author's names, not yours. The Registry page's inputs and outputs tabs are the contract.

## S012 — RECAP

Quick recap — One: source = namespace/name/provider addresses a registry module. Two: version pins the release; init downloads the code. Three: Inputs and outputs are the module's documented names. Four: module.network.vnet_subnets came back as the root's subnet_ids. Five: Registry modules are composable primitives someone else maintains.

## S013 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S014 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
