# Management Locks: Delete, Refused

## S001 — TITLE

RBAC decides who may act. A lock decides whether ANYONE may. Lab one-oh-two puts a CanNotDelete lock on a storage account — and even a subscription Owner gets told no.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Locks are independent of RBAC. Two: CanNotDelete versus ReadOnly. Three: The lock guards against the outside. Four: Locks inherit downward.

## S003 — CONCEPTWhere this lab fits

The opener wave's last beat: protection. Monitoring watches, alerts warn, RBAC governs who — but none of those stop a tired engineer's delete click. A management lock is a different kind of guardrail: not a permission, a wall. Independent of RBAC, inherited downward, enforced by Azure itself. And it has one famous gotcha this lab teaches head-on: a lock that lives in your own Terraform state does not stop your own destroy.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 102-resource-locks under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/102-resource-locks-resource-flow.svg]
The protected resource: a Standard LRS storage account with a random-suffix name — globally unique, all lowercase. The lock: CanNotDelete, scoped to the storage account's ID. Reads and writes still work — only the delete is refused. And the refusal applies to EVERYONE: portal clicks, the az CLI, even a subscription Owner. The only way through is removing the lock first.

## S006 — CODE
[main.tf lines 5-29]
The suffix again — stateful random_string, six characters, so the globally unique storage name never collides. The storage account being protected: the name runs through lower() because storage names reject capitals — then Standard tier, LRS replication.

## S007 — CODE
[main.tf lines 31-39]
The lock resource: named do-not-delete, scoped to the storage account's ID — though a resource group or subscription would work too — with lock_level CanNotDelete. The notes field carries a human-readable warning for whoever finds the lock — and the comments above spell out the difference: CanNotDelete allows reads and writes; ReadOnly would freeze even portal edits.

## S008 — CODE
[main.tf lines 41-42]
The output: locks ARE resources — they have IDs you can list and read through the API, which is how you audit what's protected.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 4 to add.

## S010 — TERMINAL

Here's the illustrative az group delete -n rg-locks output — the shape you'll see when you run it yourself. The line to notice is ScopeLocked.

## S011 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Trusting the lock inside Terraform terraform destroy removes its OWN lock first — dependency order takes the lock before the storage account — so a lock that lives only in your state protects nothing from your own destroy. The wall stands for the portal, the CLI, and other pipelines. Two: Reaching for ReadOnly ReadOnly blocks writes AND most portal operations — blades that write hidden metadata fail in confusing ways. Use CanNotDelete unless you really mean it. Three: Confusing locks with RBAC RBAC says who MAY act; a lock says whether anyone may. An Owner with full permissions still bounces off a lock.

## S012 — RECAP

Quick recap — One: A management lock is a wall, not a permission. Two: CanNotDelete refuses deletes; ReadOnly refuses changes. Three: Locks are independent of RBAC — even Owners bounce. Four: Locks inherit downward from their scope. Five: terraform destroy removes its own lock first — the wall protects against the outside.

## S013 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S014 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
