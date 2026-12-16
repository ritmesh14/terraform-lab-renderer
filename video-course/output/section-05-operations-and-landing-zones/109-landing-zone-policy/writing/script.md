# Azure Policy: The Zone Defends Itself

## S001 — TITLE

Lab one hundred nine closes the arc with enforcement: a Microsoft-built policy looked up by display name, assigned at resource-group scope, its allowed SKUs passed as JSON — and from that moment the landing zone refuses non-compliant storage.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Built-ins are looked up, not copied. Two: Assignment binds rule to scope. Three: Parameters are the policy's contract. Four: Deny is real for you too.

## S003 — CONCEPTWhere this lab fits

Six layers in, everything in this arc has been convention: good names, good groups, hardened defaults. Nothing yet STOPS a teammate from deploying a non-compliant storage account tomorrow. The final layer is governance: Azure Policy turns the zone's rules into enforcement — deny at the scope, for everyone, including Terraform. With policy in place the seven-layer landing zone is complete: groups, network, logging, storage, database, secrets, enforcement.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 109-landing-zone-policy under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/109-landing-zone-policy-resource-flow.svg]
The scope is one resource group — and the rule is a Microsoft-maintained built-in, looked up by display name so no GUID is ever hardcoded. The assignment binds rule to scope, passing the allowed SKUs — Standard LRS, Standard GRS — as JSON parameters. With deny in effect, a storage account with any other SKU is refused at creation inside the scope. The zone now defends itself.

## S006 — CODE
[main.tf lines 5-17]
The scope: one resource group the policy will police. The data source fetches the BUILT-IN definition by display name — Microsoft maintains the rule; we look up its id instead of hardcoding a GUID.

## S007 — CODE
[main.tf lines 19-39]
The assignment enforces the definition at the RG scope: definition id from the data source, resource_group_id as the boundary. Parameters pass as JSON — jsonencode turns this HCL map into the string the policy API expects, and listOfAllowedSKUs is the parameter name this particular built-in defines. Standard LRS and Standard GRS make the cut. With this built-in's deny effect, any other SKU is refused inside the scope — and the assignment's id comes back as the output.

## S008 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 2 to add.

## S009 — TERMINAL

Here's the illustrative terraform apply output — the shape you'll see when you run it yourself. The line to notice is allowed-storage-skus.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Guessing parameter names listOfAllowedSKUs is defined BY the built-in — it's the policy's contract. A wrong key isn't always a validation error; the assignment simply doesn't do what you meant. Two: Deny blocks your own applies a plan that looks clean still fails at apply if a resource violates the assignment — Terraform is not exempt from governance, by design. Three: name versus display_name name is the assignment's Azure resource name, baked into its id path; display_name is what people read in the portal. Different fields, different jobs.

## S011 — RECAP

Quick recap — One: data.azurerm_policy_definition finds built-ins by display name. Two: The assignment enforces at resource-group scope. Three: Parameters travel as jsonencode — exact keys required. Four: Deny refuses non-compliant SKUs at creation. Five: The seven-layer landing zone arc is complete.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
