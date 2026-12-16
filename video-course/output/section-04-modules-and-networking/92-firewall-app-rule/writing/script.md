# Application Rules: Egress by FQDN

## S001 — TITLE

Network rules speak IP addresses, but the internet speaks names. Lab ninety-two writes an application rule collection — the workload may reach *.ubuntu.com and github.com over HTTP and HTTPS, and every other FQDN is denied. Controlled egress, by name.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Application rules match names, not addresses. Two: One protocol block per protocol. Three: target_fqdns is the allow list. Four: Deny is the default.

## S003 — CONCEPTWhere this lab fits

The DNAT episode opened a door in; this lab controls what goes out. The deployment shape repeats one last time — the new resource is the application_rule_collection, where the Standard tier earns its price. This is how enterprises actually lock a subnet down: not by blocking IP ranges that change weekly, but by allowing exactly the names the workload needs.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 92-firewall-app-rule under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/92-firewall-app-rule-resource-flow.svg]
The workload subnet's egress — 10.32.1.0/24 — is the traffic we're controlling. It flows through the Standard-tier firewall. The application rule collection — action Allow, priority one hundred — holds one rule, sourced from the workload subnet. Allowed FQDNs over HTTP and HTTPS: *.ubuntu.com, github.com, and *.githubusercontent.com. Every other FQDN is denied — the default is no.

## S006 — CODE
[main.tf lines 1-25]
The series' hub shape, one final time: resource group rg-fw-app in eastus. The hub VNet — vnet-hub-fw-app, 10.32.0.0/16. And the reserved AzureFirewallSubnet at /26. Third episode in a row it appears — because it's the rule the firewall never bends.

## S007 — CODE
[main.tf lines 27-49]
The Standard public IP — pip-fw-app — the SNAT address the workload's egress appears to come from. The firewall: fw-app1-app, AZFW_VNet, Standard tier. Standard isn't decoration here — application rules, FQDN matching, are exactly what the Basic tier cannot do. The same single ip_configuration: reserved subnet plus public IP.

## S008 — CODE
[main.tf lines 51-78]
The new resource — again a separate collection in azurerm 3.x: app-allow, action Allow, priority one hundred, referenced to the firewall by name. One rule: allow-updates. Source is the workload subnet — 10.32.1.0/24. Two protocol blocks — Http on eighty, Https on four forty-three — and target_fqdns lists the allowed names: *.ubuntu.com, github.com, and *.githubusercontent.com. The output is the firewall's public IP — the address the outside world sees when the workload fetches an update.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 6 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Expecting IP rules to do this network rules match addresses and ports — FQDNs need application rules, and application rules need the Standard tier. Two: A network rule on the same port a network rule allowing TCP 443 allows every host on port 443 — only the application rule reads the hostname. Three: Forgetting egress still needs routing application rules only see traffic that reaches the firewall — the workload subnet must still be routed through it first. Four: Trusting wildcards blindly *.ubuntu.com matches every host under that domain — a wildcard is a promise about a whole namespace, and namespaces change.

## S011 — RECAP

Quick recap — One: Application rules match FQDNs at layer seven. Two: One protocol block each: Http on 80, Https on 443. Three: target_fqdns: *.ubuntu.com, github.com, *.githubusercontent.com. Four: Everything not allowed is denied by default. Five: The Standard tier is what makes FQDN rules possible.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
