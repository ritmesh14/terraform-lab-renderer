# Passing Lists into a Module

## S001 — TITLE

Lab seventy-four passes lists into a module — one module call builds a resource group, a virtual network, and a pair of subnets, with the names and prefixes paired by index.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Parallel lists are the contract. Two: The module computes the subnets. Three: Outputs can be lists too. Four: The module owns the naming.

## S003 — CONCEPTWhere this lab fits

Lab seventy-three passed two strings into a module. Real modules take collections: whole sets of subnets, defined once, built consistently. The design principle is aligned inputs and outputs — names and prefixes travel together in the same order, so the module never has to guess.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 74-module-vnet under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/74-module-vnet-resource-flow.svg]
One module block in the root — the caller never writes a resource. Two parallel lists go in: names and prefixes, one subnet each, paired by index. The module creates the resource group with a derived name and the virtual network. Then zipmap pairs names with prefixes and for_each builds a subnet for every pair.

## S006 — CODE
[main.tf lines 23-33]
The call: source at modules/vnet, plus the base name and location. The lists: address space, one prefix per subnet, one name per subnet — paired by index. The outputs come back whole: the vnet id and the list of subnet ids.

## S007 — CODE
[../../modules/vnet/main.tf lines 44-77]
Inside, the resource group name is derived — rg dash name — so the caller never passes one. The VNet is the block you already know, fed by the module's variables. zipmap turns the two lists into a map — name to prefix — and for_each makes one subnet per entry. Because for_each iterates a MAP, every subnet instance is keyed by its NAME — state addresses like subnet dot this bracket web stay readable, instead of indexes that silently shift when a list changes. The outputs return the vnet id, and a for-expression collects every subnet id into one list.

## S008 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 4 to add.

## S009 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Mismatched list lengths zipmap needs the same number of names and prefixes — one extra prefix is silently dropped, one missing errors at plan time. Two: Index pairing is fragile names index two pairs with prefixes index two — reorder one list and every subnet silently changes. Aligned lists are a convention, not a guarantee. Three: Expecting to pass your own resource group this module creates rg dash name itself — passing an existing RG name does nothing.

## S010 — RECAP

Quick recap — One: Parallel lists pair by index — names with prefixes. Two: zipmap inside the module turns two lists into one map. Three: for_each builds one subnet per pair. Four: Outputs can be lists — subnet_ids comes back complete. Five: The module derives its own resource group name.

## S011 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S012 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
