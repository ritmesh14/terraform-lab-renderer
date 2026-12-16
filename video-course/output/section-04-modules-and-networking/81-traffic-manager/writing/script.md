# Traffic Manager: DNS-Level Balancing

## S001 — TITLE

Two web apps on opposite sides of the planet, one DNS name that always answers with the closest one. Lab eighty-one is Traffic Manager — a load balancer that never touches a packet.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Traffic Manager answers DNS, not traffic. Two: count mirrors a regions list. Three: Performance routing picks the fastest. Four: Endpoints are typed resources.

## S003 — CONCEPTWhere this lab fits

The load balancer of lab seventy-nine works INSIDE a region. Traffic Manager works BETWEEN them — it doesn't proxy anything; it answers the DNS question with the best region, and the client's browser connects straight to that app. Same declarative idea, one layer higher.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 81-traffic-manager under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/81-traffic-manager-resource-flow.svg]
A user anywhere in the world asks for one DNS name. Traffic Manager — with the Performance routing method — decides which endpoint is fastest for THAT user. DNS returns the nearest app's hostname, and the browser connects directly. No traffic ever flows through the manager.

## S006 — CODE
[main.tf lines 6-49]
A locals list drives the whole geography — eastus and westeurope. A stateful random string — saved in state, so every plan is stable. Two counted service plans, one per region, placed by index. Two counted web apps — each on its matching plan, same index pairing.

## S007 — CODE
[main.tf lines 51-68]
The profile: Performance routing, a DNS name with a thirty second TTL. The monitor: TM health-checks every endpoint with HTTP on the root path.

## S008 — CODE
[main.tf lines 70-85]
One typed endpoint per app — target_resource_id points at the web app itself. Under Performance routing, Traffic Manager measures real latency to each endpoint's region and answers with the fastest one for THAT user — a user in Europe lands in westeurope, a user near Virginia in eastus. The second region gets the same treatment — and notice what the caller NEVER does: there's no rule, no priority, no manual selection anywhere in this file. The routing method on the profile is the single source of truth for how endpoints get chosen. And the output is the DNS name to visit.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 9 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Caching defeats the TTL thirty seconds is the DNS TTL, but browsers and operating systems cache longer — routing changes ripple slower than you'd like. Two: Index drift between plans and apps plans index zero must stay paired with apps index zero — reorder one list and apps land in the wrong regions. Three: Wrong endpoint type azureEndpoints point at Azure resources; external endpoints are a different resource for URLs outside Azure.

## S011 — RECAP

Quick recap — One: Traffic Manager answers DNS — it never proxies traffic. Two: count and a regions list place two apps in two regions. Three: Performance routing returns the lowest-latency endpoint. Four: Endpoints are typed resources targeting the apps. Five: The DNS TTL controls how fast routing changes spread.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
