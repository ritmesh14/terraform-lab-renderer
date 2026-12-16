# The Internal Load Balancer

## S001 — TITLE

Same four pieces as lab seventy-nine — frontend, pool, probe, rule — but the frontend is a private address inside a subnet, so only callers inside the VNet can ever reach it.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: An internal frontend is a private IP. Two: The frontend gets its own subnet. Three: The anatomy is unchanged. Four: No public front door.

## S003 — CONCEPTWhere this lab fits

Lab seventy-nine put a load balancer in front of the internet. The internal flavor is the classic internal-API pattern: a private address that exists only inside the VNet, ready to sit behind a firewall or gateway later. Every resource you'll see maps one-to-one onto the lab seventy-nine anatomy — the whole difference is one block.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 94-internal-load-balancer under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/94-internal-load-balancer-resource-flow.svg]
A caller inside the VNet curls one private address — 172.23.0.68 — an address the internet can never reach. The load balancer holds that address as its frontend — a static private IP allocated from the frontend subnet. The probe health-checks the backends over HTTP, exactly like the public flavor. And the rule sends port eighty traffic to healthy backends — the nginx VMs in the backend subnet, which have no public IPs at all.

## S006 — CODE
[main.tf lines 33-43]
The backends run nginx, stamped with their hostname so you can see which one answered.

## S007 — CODE
[main.tf lines 59-92]
The backend subnet holds the two nginx VMs. The frontend subnet is separate — the load balancer's private IP lives here, not with the backends. That separation is Azure's recommendation for internal balancers. One NSG rule lets HTTP flow — and nothing here has a public front door, so the rule set stays minimal.

## S008 — CODE
[main.tf lines 94-131]
Two counted NICs — private IPs only, dynamic allocation, in the backend subnet. Two counted VMs on those NICs — nginx from the cloud-init, SSH key from the root variable.

## S009 — CODE
[main.tf lines 133-160]
Here is the whole difference from lab seventy-nine: no public IP resource, no public IP id — the frontend configuration takes a subnet_id instead. A static private address — 172.23.0.68, picked from the frontend subnet. This one block makes the balancer internal. The backend pool is the same resource as always, and the associations put each backend NIC into it — the piece people forget in both flavors.

## S010 — CODE
[main.tf lines 162-181]
The probe — HTTP on the root path. Identical to the public lab. And the rule — frontend eighty to backend eighty, through the fe-internal configuration, checked by the probe. The anatomy you already know, unchanged.

## S011 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 15 to add.

## S012 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Putting the frontend IP in the backend subnet it would work, but it collapses the separation Azure recommends — the frontend subnet exists precisely so the balancer's address lives apart from the backends. Two: Expecting to test from your laptop the frontend is private — a curl from outside the VNet times out no matter how correct the rule is. Test from a VM inside, over SSH. Three: A dynamic private frontend Azure requires the balancer's private frontend to be Static — Dynamic allocation is rejected, and a static address keeps the output stable anyway.

## S013 — RECAP

Quick recap — One: The frontend is a private IP in a subnet — no public IP resource at all. Two: The frontend lives in its own subnet, separate from the backends. Three: Pool, probe, and rule are identical to the public load balancer. Four: Backends join the pool through the association resource. Five: Test an internal balancer from inside the VNet — never from outside.

## S014 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S015 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
