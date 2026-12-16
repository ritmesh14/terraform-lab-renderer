# Priority Routing: Active-Passive

## S001 — TITLE

Same two-app shape as the last lab — but now ALL traffic goes to one region, and the other waits. Lab eighty-two is failover with the Priority routing method.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Priority routing sends everything to number one. Two: Failover is automatic. Three: Priority is order, not weight. Four: The shape repeats deliberately.

## S003 — CONCEPTWhere this lab fits

Lab eighty-one used Performance routing to spread users across regions. Priority routing answers a different question: what happens when a region DIES? One endpoint takes everything; the other is a standing spare. This is the active-passive pattern — and the beauty is that the Terraform diff from the last lab is about three lines.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 82-traffic-manager-impl under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/82-traffic-manager-impl-resource-flow.svg]
One DNS name again — the user never knows which region answers. The profile routes by Priority now — and watches every endpoint's health. Priority one in eastus takes all traffic while it's healthy. Priority two in westus2 gets nothing — until the monitor catches the primary failing. Then it owns everything, with no code change.

## S006 — CODE
[main.tf lines 48-64]
The one-line difference from the last lab: traffic_routing_method Priority — plus the same DNS and monitor shape. And look closely at the monitor: protocol, port, and path are the HEALTH CONTRACT. Traffic Manager probes every endpoint on that path at regular intervals, and an endpoint that stops answering gets marked degraded — which, under Priority routing, is the very moment failover begins.

## S007 — CODE
[main.tf lines 66-83]
The primary: priority one. While the monitor says it's healthy, EVERY DNS answer points here — users connect straight to eastus  and never learn the standby's name. The standby: priority two. Same resource, same profile — different number, different fate. It costs money while it sits idle — that's the price of active-passive — and it should stay IDENTICAL to the primary: same code, same configuration, so the failover is invisible when it comes. The DNS name always resolves to whoever currently owns traffic.

## S008 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 9 to add.

## S009 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Duplicate priorities two endpoints with the same priority is an undefined winner — Azure picks arbitrarily and your failover is luck. Two: Confusing priority with weight priority chooses a failover ORDER; weighted routing splits traffic by numbers. Different methods, different meanings. Three: A health check that lies the monitor hits GET slash — an app that's up but erroring on the root path still looks healthy until it stops answering.

## S010 — RECAP

Quick recap — One: Priority routing sends all traffic to priority one. Two: The standby takes over automatically on health failure. Three: Only the routing method and endpoint priorities differ from Performance routing. Four: The monitor's GET decides who's healthy. Five: The same DNS name serves whoever currently owns traffic.

## S011 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S012 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
