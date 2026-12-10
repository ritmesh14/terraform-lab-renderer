# Lab 56 — Deployment Slots (Swap)

## S001 — TITLE

Welcome back. You have a warm staging slot from the last lab. Now the move that makes it all worth it: the swap. And here's the twist — you won't do it with Terraform, and by the end of this lesson you'll know exactly why. This is Lab fifty six.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: the swap is a runtime action, done with the Azure CLI. Two: Terraform can't swap — the desired state never changes. Three: sticky settings stay with the slot through the swap. Four: rollback is a second swap — the old build is still there.

## S003 — CONCEPTWhere this lab fits

This is the shortest lab in the section on purpose: lab fifty five built the slots, and this lab is one command that flips them. But that command carries a big lesson about what Terraform is — and what it deliberately is not.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 56-deployment-slots-swap under Section three, Web apps and databases, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/56-deployment-slots-swap-resource-flow.svg]
Here's how the pieces connect — there are only two. Staging holds the new build, warmed and ready. Production holds the live build. The swap exchanges them — and swapping again rolls back, because the old build is still sitting right there. No resources are created or destroyed. Both slots exist before and after — only which code runs where flips.

## S006 — CONCEPTWhy Terraform can't swap

Think about what Terraform does: it compares desired state with real state and reconciles them. Now look at a swap through that lens. Before: a production slot, a staging slot. After: a production slot, a staging slot. Both resources still exist with the same names, the same settings — the desired state never changed, so there is nothing for a plan to reconcile. A swap is a runtime action, and runtime actions belong to the Azure CLI. That's not a gap in Terraform — it's the boundary of what infrastructure as code means.

## S007 — TERMINAL

Here's the illustrative az webapp deployment slot swap output — the shape you'll see when you run it yourself. The line to notice is "targetSwapSlot": "production": every resource in this lab is a create, nothing changes, nothing destroys.

## S008 — CONCEPTWhat you'll see

After the swap, open the app's production URL — the one without a subdomain. It now serves what staging served a moment earlier: no redeploy, and the already-warmed instances keep running. In the portal, under the app's deployment slots, the two slots have traded builds. It is the closest thing to a teleport in Azure.

## S009 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Direction is explicit. The command says which slot swaps into which target — read it twice; a wrong direction promotes the wrong build. Two: Sticky settings stay with the slot. Settings flagged as slot settings — often a database connection string — travel with the slot, so staging keeps pointing at the test database after the swap. Three: Swap warm, not cold. The whole trick is that staging is already running its build — swapping a cold slot buys you nothing over a redeploy. Four: No Terraform resource exists for this. If you want the swap in a pipeline, it's a C L I step in that pipeline — not a resource block.

## S010 — RECAP

Quick recap — One: the swap promotes the warm slot to production. Two: desired state never changes — so Terraform can't do it. Three: az webapp deployment slot swap is the one command. Four: sticky settings travel with the slot. Five: rollback is just swapping back.

## S011 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S012 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
