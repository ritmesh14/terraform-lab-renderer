# Application Gateway, Piece by Piece

## S001 — TITLE

The backends are warm and the subnet sits empty, waiting. Lab eighty-seven fills it: an Application Gateway v2 — a load balancer that speaks HTTP — built as a chain of named blocks, listening on one public IP and proxying to lab eighty-six's machines.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: App Gateway is Layer 7. Two: The config is a named chain. Three: v2 has hard requirements. Four: Backends arrive as input.

## S003 — CONCEPTWhere this lab fits

Lab eighty-six built two nginx backends, one VNet, and — deliberately — an empty subnet with nothing in it. This lab is the reason it was empty: the Application Gateway v2 deploys into that reserved subnet and becomes the backends' only front door. Its configuration reads like a chain — a listener waits for HTTP, a routing rule hands traffic to a backend pool, and HTTP settings say how to reach it. Every link references the next BY NAME. And the backend IPs arrive as a variable — the exact list lab eighty-six output, closing the contract between the two configs.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 87-app-gateway-impl under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/87-app-gateway-impl-resource-flow.svg]
Clients browse to one public IP — Standard SKU, Static allocation, because v2 requires it. The listener waits for plain HTTP on port eighty, on that frontend. The routing rule ties the listener — BY NAME — to a pool and a set of HTTP settings, with priority one. The pool holds the backend IPs passed in from lab eighty-six; the settings say how the gateway talks to them — plain HTTP on port eighty. And every request is proxied to the nginx backends — each page stamped with the hostname that served it, so you can watch the balancing happen.

## S006 — CODE
[main.tf lines 1-20]
The header lists the whole anatomy before the code does: an L7 load balancer — path, cookie, WAF aware — made of frontend port, frontend IP, pool, settings, listener, and rule. The input contract: backend_ips, a list of strings — lab eighty-six's backend_ips output plugs in here. The resource group: rg-appgw-impl, eastus.

## S007 — CODE
[main.tf lines 22-45]
The VNet and its dedicated appgw subnet — the comment warns that v2 wants a /26 or larger, and the gateway must have the subnet to itself. The public IP clients browse to — Static allocation, Standard SKU, both required by an App Gateway v2.

## S008 — CODE
[main.tf lines 47-77]
The gateway itself — and the sku block: Standard_v2, with capacity one as the minimum instance count. gateway_ip_configuration places the gateway's own interface in the dedicated subnet. A frontend port named http on eighty — and the frontend configuration named fe, bound to the public IP.

## S009 — CODE
[main.tf lines 79-92]
The backend pool: be-pool, its ip_addresses fed straight from var.backend_ips — lab eighty-six's list, unchanged. The HTTP settings: how the gateway talks to the pool — HTTP on port eighty, no cookie affinity, a sixty-second request timeout.

## S010 — CODE
[main.tf lines 94-115]
The listener: HTTP, waiting on the frontend named fe and the port named http — both referenced BY NAME. The routing rule closes the chain — listener to pool to settings, all by name — and v2 requires that priority, where one means highest. The output is the address you browse to — and the gateway proxies every request to the nginx backends from lab eighty-six.

## S011 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 5 to add.

## S012 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: A name mismatch anywhere in the chain the rule references the listener, pool and settings BY NAME — 'listener' must match the http_listener block's name exactly, or the plan fails on the spot. Two: Standard_v2 with a Basic public IP v2 requires a Standard SKU IP with Static allocation — a Basic IP is rejected when the gateway is created. Three: An empty var.backend_ips the pool is whatever the variable holds — run this without lab eighty-six's IPs and the gateway happily balances to nothing.

## S013 — RECAP

Quick recap — One: Application Gateway is a Layer 7 HTTP load balancer. Two: Standard_v2 needs a dedicated subnet and a Standard static IP. Three: The config is a chain: listener, routing rule, pool, settings. Four: Blocks reference each other by name; priority orders the rules. Five: var.backend_ips carries lab eighty-six's backends into the pool.

## S014 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S015 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
