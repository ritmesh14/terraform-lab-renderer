# Calling Your First Module

## S001 — TITLE

Every resource group in this course started with the same four lines. Lab seventy-three ends the copy-paste: a module is a folder of Terraform files you call like a function — inputs go in, outputs come back.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: A module is a folder of Terraform files. Two: The module block is the call. Three: Outputs come back as module.name.output. Four: Terraform init wires modules in.

## S003 — CONCEPTWhere this lab fits

Labs one through seventy-two wrote every resource inline in one folder. That was deliberate — you learned the resources themselves first. Section four changes the unit of reuse: whole folders of infrastructure, called like functions. It's the same principle you already know from programming — composable primitives: small pieces that do one thing well.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 73-module-resource-group under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/73-module-resource-group-resource-flow.svg]
The root config holds one module block — and no resources of its own. Source points at modules/rg-only, and the body passes name and location. Inside the module the resource group is created, and its id flows back to the caller as an output.

## S006 — CODE
[main.tf lines 26-35]
The module block: named rg, sourced from the modules folder at a relative path. Inputs are just arguments — name and location, the same values we've always passed. And the outputs read back with module dot rg dot id — the module's results become root outputs.

## S007 — CODE
[../../modules/rg-only/main.tf lines 1-43]
The module itself opens with a comment contract — one line saying exactly what goes in and what comes back. That's what makes a primitive composable: the contract IS the interface. Its inputs are declared like any variables — name and location, both required. The resource inside is the same resource group block you've written all course — just driven by the module's variables instead of literals. And the outputs hand the id and name back to the caller — outputs aligned with inputs, minimal plumbing.

## S008 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 1 to add.

## S009 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Forgetting init after adding a module Terraform reads module sources during init — a new module block without a fresh init fails instantly with an unreadable module directory error. Two: Wrong output syntax module.rg is the output namespace — you need module.rg.id, never rg.id or module.rg.this. Three: Assuming modules hide anything The module's resources still land in YOUR state, with module-prefixed addresses — a module organizes, it doesn't isolate.

## S010 — RECAP

Quick recap — One: A module is a folder of Terraform files, pointed at by source. Two: The module block is the call — its body passes the inputs. Three: Outputs come back as module.name.output. Four: A new or moved module always needs terraform init. Five: Module resources live in your state with module-prefixed addresses.

## S011 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S012 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
