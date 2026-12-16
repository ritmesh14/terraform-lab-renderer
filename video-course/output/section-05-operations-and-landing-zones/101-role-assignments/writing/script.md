# RBAC as Code: Who Am I?

## S001 — TITLE

You can't hardcode your own object ID into a config — it's different for every person who runs it. Lab one-oh-one grants the Reader role to whoever is signed in, using a data source that answers one question: who am I?

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: A data source reads facts. Two: RBAC is who, what, where. Three: Built-in roles resolve by name. Four: Access control is infrastructure.

## S003 — CONCEPTWhere this lab fits

Sections one through four built resources; section five operates them — and operating real systems means deciding who may see and change them. This is the section's access-control beat: RBAC written as code. The assignment is the same declarative three-part sentence Azure uses everywhere: WHO gets WHAT role at WHICH scope — with the who filled in at plan time, not write time. And because the grant is a Terraform resource, terraform plan shows it before it exists — you review access changes the way you review everything else.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 101-role-assignments under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/101-role-assignments-resource-flow.svg]
The who-am-I data source: azurerm_client_config reads the identity behind the az login Terraform is already using — and returns its object_id. No hardcoding. The role assignment is the sentence's middle: that object_id — the WHO — is granted Reader, the WHAT. Read-only: see everything, change nothing. And the WHERE: a fresh resource group, rg-rbac — the scope the assignment covers. Assignments can also target subscriptions, management groups, or single resources.

## S006 — CODE
[main.tf lines 5-14]
The who-am-I data source. It takes no arguments — empty braces, nothing to configure, because the provider already knows who you are. It simply reads the credentials Terraform is ALREADY authenticated with and exposes the tenant, the subscription, and the object_id we need. The scope: a fresh resource group named rg-rbac, in eastus.

## S007 — CODE
[main.tf lines 16-26]
The assignment block. scope takes this resource group's ID — the same block could point at a subscription, a management group, or a single resource. Reader at the group covers every resource inside it, the same way a lock will in the next lab. The WHAT and the WHO: role_definition_name Reader — resolved from the built-in role's definition automatically — and principal_id straight from the data source, so this config works for whoever runs it.

## S008 — CODE
[main.tf lines 28-30]
The output is the assignment's Azure ID — and note it embeds a generated GUID as the assignment's name, which is why an identical grant elsewhere always produces a brand-new ID rather than a duplicate.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 2 to add.

## S010 — TERMINAL

Here's the illustrative terraform output assignment_id output — the shape you'll see when you run it yourself. The line to notice is Microsoft.Authorization/roleAssignments.

## S011 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Custom roles by name role_definition_name only resolves BUILT-IN roles — a custom role needs role_definition_id, its full definition path. Two: Hardcoding the object ID the data source exists so the config works for whoever runs it — a hardcoded principal breaks for every teammate who applies. Three: Testing access too soon new assignments take a few minutes to propagate through Azure AD — a permission check right after apply can still be denied.

## S012 — RECAP

Quick recap — One: azurerm_client_config is the who-am-I data source. Two: An assignment is who, what, where — principal, role, scope. Three: Reader is read-only: see everything, change nothing. Four: Built-in roles resolve by name; custom roles need IDs. Five: Access control is versionable infrastructure.

## S013 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S014 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
