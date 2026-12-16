# Managed Identity and Least-Privilege RBAC

## S001 — TITLE

The last lab of the section removes Azure secrets from a VM entirely. Lab one hundred thirteen gives a Linux VM a system-assigned identity — no key, no SAS — and grants it exactly one read on exactly one storage account.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: SystemAssigned gives the VM an identity. Two: The principal id is knowable. Three: RBAC grants are scope plus role plus principal. Four: Least privilege means one role, one scope.

## S003 — CONCEPTWhere this lab fits

Section five closes with the identity question. A role assignment grants a role to a principal — but for a virtual machine, who IS the principal? Lab one hundred thirteen answers it: a system-assigned managed identity. Azure creates the identity, the VM holds it, and the role assignment — the same resource shape you met earlier in the course — grants it exactly one read on exactly one account. Govern, monitor, alert, secure: the landing-zone story, complete.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 113-managed-identity-rbac under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/113-managed-identity-rbac-resource-flow.svg]
The VM carries one extra line: identity type SystemAssigned. Azure creates the identity — no secret is stored anywhere, not even in state. That identity is a service principal in Azure AD. Its principal_id is known the moment the VM exists — Terraform reads it from identity[0]. The role assignment grants that principal exactly one role: Storage Blob Data Reader. Scoped to one storage account. From inside the VM, blobs are read with RBAC — no key, no SAS. Least privilege, end to end.

## S006 — CODE
[main.tf lines 29-59]
A stateful random suffix — saved in state, so plans stay stable. One resource group for the whole lab. The storage account — lower plus suffix: storage names must be globally unique, lowercase, three to twenty-four characters. And a private container. Without the RBAC grant coming below, nothing can read it.

## S007 — CODE
[main.tf lines 61-86]
The virtual network — a dedicated range, no public IP in this lab. One subnet carved out of it. And the VM's NIC — attached to the subnet with a dynamic private address.

## S008 — CODE
[main.tf lines 88-111]
A plain Linux VM — B1s, admin user, the NIC from a moment ago. The SSH key arrives from a sensitive root variable — that's the ADMIN story. And here it is — identity type SystemAssigned. One line, and the VM becomes an Azure AD principal with no credential anywhere. Disk and image: Standard SSD, Canonical Ubuntu 22.04.

## S009 — CODE
[main.tf lines 113-124]
The role assignment — the same resource shape you already know. Scope is the storage account's own id: not the resource group, just the one account. Role: Storage Blob Data Reader — read blobs, nothing else. The principal: identity[0].principal_id — the identity block is a list, and SystemAssigned fills exactly one entry. Two outputs: the principal id for portal IAM checks, and the storage name for the CLI.

## S010 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 9 to add.

## S011 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Dropping the index in identity[0] the identity block is a list — SystemAssigned fills exactly one entry, and Terraform will not auto-unwrap it. principal_id without the bracket-zero index is a plan-time type error. Two: Scoping the grant too wide scope set to the resource group hands the VM blob-read on every account in it. Least privilege means the storage account's OWN id — exactly what this lab uses. Three: Confusing managed identity with keyless everything the identity removes AZURE credentials — the VM reads blobs with RBAC. The admin SSH key is a separate story: still sensitive, still in state.

## S012 — RECAP

Quick recap — One: identity type SystemAssigned gives the VM an Azure AD identity. Two: The principal id appears in state as identity[0].principal_id. Three: azurerm_role_assignment is the same resource you already know. Four: Scope, role, principal — all three set the blast radius. Five: Storage Blob Data Reader on one account: least privilege, end to end.

## S013 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S014 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
