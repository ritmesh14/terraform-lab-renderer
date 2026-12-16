# The Load Balancer, Piece by Piece

## S001 — TITLE

One public address, two nginx backends, and the four pieces that tie them together. Lab seventy-nine builds the Standard Load Balancer the way Azure actually shapes it.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Four pieces make a load balancer. Two: Backends join the pool by association. Three: Probes decide who gets traffic. Four: The rule maps ports end to end.

## S003 — CONCEPTWhere this lab fits

Virtual machines fail. Lab thirty-five gave you two machines; this lab puts something in front of them that notices when one dies. The load balancer is the first real traffic-shaping resource of the section — every piece of it is declarative: the pool, the probe, the rule, all separate resources Terraform tracks individually.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 79-load-balancer under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/79-load-balancer-resource-flow.svg]
Clients hit one public address — the frontend IP owned by the load balancer. The load balancer itself holds a frontend configuration and a backend pool. The probe asks every backend for a page every five seconds. And the rule sends port eighty traffic only to backends the probe says are healthy.

## S006 — CODE
[main.tf lines 9-25]
The backends run nginx — installed by this cloud-init at first boot, with a hostname banner page.

## S007 — CODE
[main.tf lines 84-121]
Two counted NICs — no public IPs; the load balancer owns the address. Two counted VMs behind them, nginx inside, SSH key from the root variable.

## S008 — CODE
[main.tf lines 123-157]
The public IP clients hit. The load balancer: Standard SKU, one frontend configuration named fe bound to that public IP. The backend pool — and an association resource per NIC that puts each backend INTO the pool.

## S009 — CODE
[main.tf lines 159-183]
The probe: HTTP GET on the root path every five seconds — two successes before a backend counts as healthy. The rule ties it together: frontend eighty to backend eighty, through the fe configuration, checked by the probe. And one mechanic worth knowing: a Standard load balancer distributes by a five-tuple hash — source, destination, ports, and protocol — so each connection sticks to ONE backend while NEW connections spread across the pool. That's why both VMs serve the page when you refresh.

## S010 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 16 to add.

## S011 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Skipping the pool association a NIC next to a load balancer joins nothing — only the association resource puts a backend in the pool. Two: A probe path that 404s the probe hits GET slash — an app that returns anything but two hundreds drains out of the pool. Three: SKU mismatches a Standard load balancer requires a Standard public IP — mixing Basic and Standard fails at creation.

## S012 — RECAP

Quick recap — One: Frontend IP, backend pool, probe, rule — four separate resources. Two: Backends join the pool via an association resource. Three: Probes run constantly; only healthy backends get traffic. Four: The rule maps frontend port to backend port. Five: Backends need no public IPs — the balancer owns the address.

## S013 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S014 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
