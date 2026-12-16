# DNAT: SSH to the Firewall, Land on the VM

## S001 — TITLE

The workload VM has no public IP — so how do you ever SSH to it? Lab ninety-one answers with destination NAT: one rule translates port twenty-two on the firewall's public address into port twenty-two on the private VM. You SSH to the firewall; you land on the workload.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: DNAT rewrites the destination. Two: Rule collections are separate resources. Three: The rule matches the firewall itself. Four: translated_address is the landing spot.

## S003 — CONCEPTWhere this lab fits

The routing episode steered outbound traffic through the firewall. This one opens a controlled door inbound. The deployment half repeats the pattern you now know — hub VNet, reserved subnet, Standard public IP, firewall — and the new material is a single nat_rule_collection resource: SSH from anywhere hits the firewall's edge and is translated straight onto the private workload.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 91-firewall-nat-rule under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/91-firewall-nat-rule-resource-flow.svg]
You SSH to the firewall's public address, port twenty-two. That address is the Standard public IP — the edge the firewall listens on. The firewall carries the NAT rule collection — priority one hundred, action Dnat. The rule matches destination port twenty-two on the firewall's own public IP. And translates the destination to the workload's private IP, same port — your SSH session lands on a VM that has no public address at all.

## S006 — CODE
[main.tf lines 6-28]
The variable: workload_private_ip — the VM's private address, where the DNAT rule will land your SSH session. The hub VNet — vnet-hub-fw-nat, 10.31.0.0/16 — in its own resource group, rg-fw-nat. And the reserved subnet: AzureFirewallSubnet at /26. The name requirement is the same in every episode of this series.

## S007 — CODE
[main.tf lines 30-51]
A Standard public IP — pip-fw-nat. This is the address you SSH to. The firewall: fw-app1-nat, AZFW_VNet, Standard tier — the same deployment as the last two episodes. One ip_configuration pairs the subnet and the public IP, and the firewall is up.

## S008 — CODE
[main.tf lines 53-75]
Now the new resource. In azurerm 3.x, rule collections are SEPARATE resources — no longer nested blocks inside the firewall. This one: nat-ssh, priority one hundred, action Dnat, tied to the firewall by azure_firewall_name. The rule: ssh-to-workload. Any source, destination port twenty-two — and destination_addresses is the firewall's own public IP, read from the resource, not typed. Translated port twenty-two, translated address the workload variable, protocol TCP. The output is the public IP to SSH at — and the DNAT rule does the rest.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 6 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Hardcoding the public IP into the rule destination_addresses must reference the resource — a literal IP silently breaks the day the address changes. Two: Nesting the collection inside the firewall in azurerm 3.x a nested nat_rule_collection is a schema error — the collection is its own resource, tied by azure_firewall_name. Three: DNAT to an unreachable address translated_address points at the workload — a wrong variable value means SSH connects to the firewall and dies there. Four: Leaving the door wide open source_addresses star forwards SSH from the entire internet — fine for a lab, a scoped source list in production.

## S011 — RECAP

Quick recap — One: DNAT rewrites the destination: firewall public 22 → workload private 22. Two: Rule collections are separate resources in azurerm 3.x. Three: destination_addresses references the firewall's own public IP. Four: translated_address is the workload's private IP, from a variable. Five: You SSH to the firewall's public address and land on the private VM.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
