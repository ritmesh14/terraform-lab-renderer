# Writing Your Own Azure Policy

## S001 — TITLE

Lab one hundred ten stops asking for tags and starts enforcing them: we author our OWN Azure Policy definition — a deny rule that refuses any resource group missing a costcenter tag — as a Terraform resource, versioned like everything else.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: A policy definition is a resource. Two: policy_rule is JSON built by jsonencode. Three: Custom versus BuiltIn. Four: mode decides what gets evaluated.

## S003 — CONCEPTWhere this lab fits

The last lab assigned a policy Microsoft wrote — a built-in shipped inside Azure. Built-ins cover the common rules, but every organization eventually has one Azure doesn't ship. Ours: every resource group must carry a costcenter tag. The custom definition is still just a resource — Terraform plans it, versions it, and destroys it like anything else. Governance becomes code.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 110-custom-policy-definition under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/110-custom-policy-definition-resource-flow.svg]
The custom definition lives at the subscription scope — the rule WE wrote: no costcenter tag, no resource group. The assignment wires that definition into one resource group — and this time policy_definition_id points at OUR definition, not a built-in. Our own resource group carries the tag, so its creation sails through the rule it lives under. Any future resource group missing costcenter is refused at the ARM layer — before a single resource inside it is ever created.

## S006 — CODE
[main.tf lines 20-26]
First the resource group — and note it already carries the costcenter tag our policy will demand. The tag is right there in the block: costcenter equals cc-100. Our own resources must satisfy our own policy.

## S007 — CODE
[main.tf lines 28-40]
The definition resource: named require_costcenter, stored at the subscription scope like every policy definition. policy_type Custom — ours, not Microsoft's. And mode All: the rule evaluates every resource kind, not just the ARM-indexed subset. The display name is what a human sees in the portal when the deny fires.

## S008 — CODE
[main.tf lines 41-53]
policy_rule must be a JSON string — jsonencode builds it from this HCL map, so Terraform validates the structure before Azure ever sees it. The if side — when does this rule match? allOf demands BOTH: the type is a resource group, AND tags.costcenter does not exist. Field names come straight from Azure's ARM payload. The then side — what happens on a match: effect deny. The creation or update request is refused outright. And parameters is empty — the rule is fixed, nothing for the assignment to tune.

## S009 — CODE
[main.tf lines 55-66]
The assignment — the exact same resource shape as the built-in lab, scoped to our resource group. The one meaningful difference: policy_definition_id points at azurerm_policy_definition dot require_costcenter — the definition we just wrote. And the output hands back the definition's id — the subscription scope plus the name.

## S010 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 3 to add.

## S011 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Hand-typing the policy JSON Azure expects policy_rule as a JSON string — building it with jsonencode means Terraform checks the shape, while a hand-typed heredoc hides its misplaced commas until Azure rejects the definition. Two: A non-compliant resource of your own deny refuses creation and updates — if the assignment lands before a resource group missing the tag, Terraform's own apply gets refused. Our RG carries the tag, so it passes its own rule. Three: Expecting deny to clean up deny blocks new requests; it never touches resources that already exist. Untagged groups created yesterday stay put — remediation is a different effect entirely.

## S012 — RECAP

Quick recap — One: azurerm_policy_definition stores a rule WE authored, at subscription scope. Two: policy_type Custom marks it ours — BuiltIn was Microsoft's. Three: policy_rule is JSON: if allOf matches, then effect deny. Four: The assignment's policy_definition_id points at our own definition. Five: Same assignment shape as the built-in lab — only the definition source changed.

## S013 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S014 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
