# Scale Sets: Identical Machines That Grow

## S001 — TITLE

Lab eighty replaces counted VMs with a scale set — identical instances that Azure adds and removes for you, behind the same load balancer anatomy, driven by a CPU rule.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: A scale set is ONE resource. Two: The pool wiring lives in the NIC block. Three: Autoscale is its own resource. Four: ISO durations drive the timing.

## S003 — CONCEPTWhere this lab fits

Lab seventy-nine scaled by hard-coding count equals two. The scale set makes the count a living number: Azure grows and shrinks it based on real CPU load, while Terraform's job stays the same — declare the shape, declare the policy. Note the provider quirk marked in the code: the VM size is the sku attribute here, not size.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 80-vmss under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/80-vmss-resource-flow.svg]
The same public frontend as lab seventy-nine. The same load balancer anatomy — frontend, pool, probe, rule. The scale set: one resource holding every instance, its NICs wired to the pool from inside the block. And the autoscale setting watching CPU — adding instances above seventy-five percent, removing them below twenty-five.

## S006 — CODE
[main.tf lines 71-117]
The frontend IP and the balancer — the same anatomy you built in the last lab. Pool, probe, and rule — unchanged from lab seventy-nine.

## S007 — CODE
[main.tf lines 119-159]
The scale set: note the attribute holding the VM size is sku in this provider version — and instances sets the starting count. The wiring is INSIDE: each instance's ip_configuration joins the load balancer backend pool directly — no separate NIC resources, no association resources.

## S008 — CODE
[main.tf lines 161-216]
The autoscale setting targets the scale set, with one profile holding the capacity bounds — default two, minimum two, maximum five. Scale OUT: average CPU over five minutes above seventy-five percent adds one instance, after a one-minute cooldown. Scale IN: below twenty-five percent removes one — the same shape, reversed.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 12 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: instances below the minimum the autoscale profile enforces its bounds — an instances value under minimum is corrected the moment the setting exists. Two: Looking for separate NIC resources the scale set manages its own NICs inside the network_interface block — separate NIC resources would fight it. Three: Reading PT1M as Terraform syntax PT1M and PT5M are ISO-8601 durations — plain strings to Terraform, timing instructions to Azure.

## S011 — RECAP

Quick recap — One: A scale set is one resource managing every instance. Two: Backend pool wiring lives inside the ip_configuration block. Three: Autoscale is a separate monitor setting with bounds and rules. Four: CPU thresholds drive scale out and scale in. Five: The VM size is the sku attribute in this provider version.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
