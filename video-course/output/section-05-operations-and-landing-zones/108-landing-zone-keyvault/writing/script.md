# Key Vault: The Zone Keeps Secrets

## S001 — TITLE

Lab one hundred eight is where the zone's secrets live: a Key Vault with purge protection, an access policy naming exactly who may do exactly what, and one stored secret an app pulls at runtime.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: A vault is tenant-bound. Two: Access policies are allow-lists. Three: Soft delete plus purge protection. Four: Secrets replace hardcoded credentials.

## S003 — CONCEPTWhere this lab fits

The last layer gave the database an admin password — a variable that travels through plans and sits in state. The security layer of the landing zone fixes the pattern: credentials live in Key Vault, and applications pull them at runtime. This episode places the vault in the security group, locks it to the tenant, and hands the current user the full secret lifecycle. What's still missing is a zone that defends itself — that's the final layer, next episode: Azure Policy.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 108-landing-zone-keyvault under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/108-landing-zone-keyvault-resource-flow.svg]
The vault belongs to the security side of the zone — and a data source tells Terraform which tenant, and which user, it runs as. The vault is tenant-bound, with seven-day soft delete and purge protection on. The access policy inside allow-lists the current user for the whole secret lifecycle — Get, List, Set, Delete, Purge, Recover. One secret lives inside — sql-admin-password — the credential an application pulls at runtime instead of hardcoding.

## S006 — CODE
[main.tf lines 7-18]
A data source reads facts about the identity Terraform runs as: the tenant id and your object id. A vault is locked to a tenant, and an access policy must name exactly WHO gets which permissions. The stateful suffix — vault names are globally unique too.

## S007 — CODE
[main.tf lines 26-45]
The vault: standard SKU, tenant-bound, in the security resource group. Recovery settings: soft delete for seven days, and purge protection on — even with permission, a purge is refused inside that window. Deleted secrets are recoverable, by design. The access policy is the classic permission model: an explicit allow-list per identity. This one gives the current user the whole secret lifecycle — Get, List, Set, Delete, Purge, Recover.

## S008 — CODE
[main.tf lines 47-57]
One stored secret — sql-admin-password — the app pulls at runtime instead of hardcoding credentials. Its value is derived from the stable suffix, and the vault name comes back out for other tools to reference.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 4 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Destroy, then recreate — too fast purge protection means a destroyed vault stays soft-deleted, holding its NAME for seven days; recreating the same name in that window collides. Lab teardowns need a fresh suffix. Two: An access policy without Set Terraform itself needs Set to write the secret resource — a read-only policy makes the apply fail. Grant the pipeline every permission it exercises. Three: Forgetting the vault doesn't hide state the secret's VALUE lives in Terraform state in plain text — the vault protects runtime access, not your state file.

## S011 — RECAP

Quick recap — One: Key Vault is tenant-bound via the client config data source. Two: Access policies are explicit allow-lists per identity. Three: Soft delete seven days; purge refused even with permission. Four: Secrets replace hardcoded credentials at runtime. Five: The secret value is still plain text in state.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
