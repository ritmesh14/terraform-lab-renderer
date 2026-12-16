# The Backends Behind the Gateway

## S001 — TITLE

Before a Layer 7 gateway can balance traffic, it needs backends to balance to. Lab eighty-six builds the pool side: two nginx VMs with hostname-stamped pages, plus one deliberately empty subnet reserved for the gateway itself.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: The gateway owns an empty subnet. Two: Two subnets, two jobs. Three: Backends are private-only. Four: Outputs are the contract.

## S003 — CONCEPTWhere this lab fits

That closes the peering arc. The last topic of the section is Layer 7 — the Application Gateway, a load balancer that speaks HTTP. Lab seventy-nine's Standard Load Balancer saw ports; an Application Gateway sees paths, cookies and hosts. But first it needs something to balance. This lab builds the food: one VNet with a reserved empty subnet for the gateway, and two counted nginx backends whose pages stamp their own hostname — so when lab eighty-seven balances requests, you can SEE which backend answered.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 86-app-gateway-vms under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/86-app-gateway-vms-resource-flow.svg]
One resource group in eastus, and one VNet that holds the whole lab. vnet-appgw on 10.26.0.0/16 — a single address space for the gateway and its backends. Two subnets with two different jobs: snet-appgw sits empty — reserved, because a gateway must own its subnet alone — and snet-backends is where the workloads live. Two counted NICs and two nginx VMs in the backends subnet, private IPs only — each serving a page stamped with its own hostname, and their addresses flow out as outputs for lab eighty-seven.

## S006 — CODE
[main.tf lines 6-27]
The SSH key variable, sensitive as always — kept out of CLI output. A locals block holds the cloud-init: install nginx, enable it, and overwrite the index page with the VM's own hostname — the banner that makes each backend identifiable. The resource group everything lands in: rg-appgw, eastus.

## S007 — CODE
[main.tf lines 29-52]
The VNet — 10.26.0.0/16, one space for gateway and backends alike. The first subnet is the special one: snet-appgw, dedicated to the Application Gateway — nothing else can share it, and lab eighty-seven deploys the gateway right here. The second subnet, snet-backends — the lane the gateway will proxy requests into.

## S008 — CODE
[main.tf lines 54-98]
Two counted NICs — nic-appgw-be-zero and -one — private IPs only, Dynamic allocation, wired into the backends subnet. Two counted VMs on those NICs — and custom_data base64-encodes the cloud-init at the call site, exactly the contract you met in lab seventy-eight. Ubuntu 22.04 LTS, SSH key from the root variable — the standard machine shape. And the outputs ARE the contract with lab eighty-seven: the NIC ids, the backend private IPs for the pool, the reserved appgw subnet id, and the VNet id.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 8 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Putting anything in the gateway's subnet the appgw subnet must stay empty — a NIC or VM sharing it makes gateway creation fail in lab eighty-seven. It sits unused here on purpose. Two: Reserving a subnet that's too small Application Gateway v2 wants a /26 or larger — a /28 looks fine until the gateway lands and creation fails. Three: Forgetting base64encode custom_data expects base64 — the call wraps local.cloud_init in base64encode, and raw YAML would be silently undecodable.

## S011 — RECAP

Quick recap — One: One VNet, two subnets — one reserved for the gateway. Two: snet-appgw stays deliberately empty until lab eighty-seven. Three: Two counted NICs and VMs, private IPs only. Four: cloud-init installs nginx and stamps each page with its hostname. Five: Outputs backend_ids, backend_ips and appgw_subnet_id feed lab eighty-seven.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
