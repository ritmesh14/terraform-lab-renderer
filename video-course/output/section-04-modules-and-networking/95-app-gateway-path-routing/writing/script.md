# Routing by URL Path

## S001 — TITLE

One domain, three services: slash images goes to one VM, slash video to another, everything else to a third. Lab ninety-five teaches the Application Gateway's url_path_map — routing by URL path.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Path routing lives in the url_path_map. Two: One listener, three pools. Three: Pools here hold private IPs. Four: The gateway keeps its own subnet.

## S003 — CONCEPTWhere this lab fits

Labs eighty-six and eighty-seven built an Application Gateway with a Basic rule — one listener, one pool, everything to the same backends. Real gateways route by URL: the same hostname serves several services, each on its own pool. Same gateway resource, one new block — that's the whole lab.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 95-app-gateway-path-routing under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/95-app-gateway-path-routing-resource-flow.svg]
The browser asks for one public address — but the path after the domain decides the destination. Inside the gateway, one listener feeds a url_path_map — the piece that reads the path. The map matches slash images star to be-images, slash video star to be-video, and sends everything unmatched to the default pool. Each pool holds exactly one backend's private IP, pulled by index — so the page you get back tells you which rule fired.

## S006 — CODE
[main.tf lines 47-69]
The gateway's subnet is dedicated and empty — an Application Gateway must be alone in its subnet. The backends live next door in their own subnet.

## S007 — CODE
[main.tf lines 71-108]
Three counted NICs — and the mapping is deliberate: index zero serves images, index one video, index two the default. Three nginx VMs — identical pages; the gateway, not the app, decides who answers.

## S008 — CODE
[main.tf lines 110-144]
One public IP, Standard SKU — clients browse here. The gateway itself: v2 SKU, capacity one. It sits in the appgw subnet, and the frontend binds the public IP on port eighty.

## S009 — CODE
[main.tf lines 146-168]
Three backend pools — and note how each is filled: ip_addresses is a list holding one NIC's private IP, pulled by index. The pools are wired by reference, not by hand. One shared http-settings block — the gateway talks plain HTTP to every pool.

## S010 — CODE
[main.tf lines 170-205]
One listener on the frontend — exactly like the gateway from lab eighty-seven. The routing rule changes type: PathBasedRouting, pointing at a url_path_map named urlpaths — the name must match the map below. The map: anything unmatched goes to be-default through the shared settings. And the path rules: slash images star to be-images, slash video star to be-video. Three services, one hostname.

## S011 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 12 to add.

## S012 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Putting anything else in the gateway subnet the App Gateway requires a subnet it owns completely — a NIC or VM in snet-appgw makes gateway creation fail. Two: Name mismatches between rule and map url_path_map_name in the routing rule must equal the url_path_map's name exactly — urlpaths here. One typo and the gateway never starts. Three: Forgetting the default pool a request whose path matches no rule doesn't get dropped — it goes to the map's default. No default, no routing.

## S013 — RECAP

Quick recap — One: url_path_map plus path_rule blocks route by URL path. Two: PathBasedRouting on the rule turns on the map. Three: Unmatched paths fall through to the default pool. Four: Each pool holds a backend NIC's private IP by index. Five: The gateway keeps a dedicated, empty subnet.

## S014 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S015 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
