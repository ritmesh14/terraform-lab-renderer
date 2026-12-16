# The Workload We'll Watch

## S001 — TITLE

Sections one through four taught you to build. Section five asks a different question: what is it doing right now? Lab ninety-eight stands up the workload the rest of the section will watch — a small Ubuntu VM whose CPU curve becomes the course's monitoring story.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Monitoring needs a real workload. Two: The baseline pattern returns. Three: Sensitive inputs stay hidden. Four: Outputs are cross-lab bridges.

## S003 — CONCEPTWhere this lab fits

Sections one through four built infrastructure — foundations, meta-arguments, web apps and databases, then modules and load balancing. Section five changes the verb: we stop building and start operating. Monitoring, alerts, log collection, access control, deletion protection — the practice of running what you've already deployed. Lab ninety-eight is the hand-off: the baseline pattern from section one, rebuilt as the workload this whole section will observe.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 98-monitor-infra under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/98-monitor-infra-resource-flow.svg]
Everything lands in one resource group — rg-monitor, in eastus. The virtual network claims the whole ten dot thirty-four range — a slash sixteen. A subnet carves ten thirty-four dot one dot zero slash twenty-four out of it — where the VM will live. The NIC attaches inside that subnet with a dynamic private IP. And the VM: Ubuntu twenty-oh-four on a B1s, SSH-key login only — the workload whose Percentage CPU the next lab will alert on.

## S006 — CODE
[main.tf lines 7-18]
The SSH key arrives as a sensitive variable — sensitive values are hidden from plan and apply output, so the key never lands on screen. The resource group — the folder every other resource in this lab is placed into.

## S007 — CODE
[main.tf lines 20-34]
The virtual network claims ten thirty-four dot zero slash sixteen — the whole private range. The subnet carves ten thirty-four dot one dot zero slash twenty-four out of it.

## S008 — CODE
[main.tf lines 36-47]
The network interface — the VM's virtual NIC, attached to the subnet by its ip_configuration block, with a dynamic private IP leased from the subnet.

## S009 — CODE
[main.tf lines 49-76]
The VM itself: a Standard_B1s — the cheapest burstable size, fine for generating a CPU metric — with the NIC attached by ID. Access and image: SSH-key login from the sensitive variable, and Ubuntu 22.04 LTS from Canonical's image reference. And the whole point of the lab: the output exports the VM's FULL Azure resource ID — the exact string lab ninety-nine's metric alert will point at.

## S010 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 5 to add.

## S011 — TERMINAL

Here's the illustrative terraform output vm_id output — the shape you'll see when you run it yourself. The line to notice is Microsoft.Compute/virtualMachines/vm-monitor.

## S012 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Skipping the tfvars file the SSH key comes from terraform.tfvars or a -var flag — with no value, Terraform stops and prompts before doing anything. Two: Assuming sensitive means secret sensitive hides the value from output, but the key sits in plain text in the state file — guard state like a password. Three: Destroying the watched thing the alert we build next lives in its own resource group, so destroying this lab leaves a watcher pointed at a deleted resource ID.

## S013 — RECAP

Quick recap — One: Monitoring needs a real workload — this lab is the thing being watched. Two: The baseline chain: resource group, VNet, subnet, NIC, VM in one file. Three: The SSH key is a sensitive variable, hidden from plan output. Four: Ubuntu 22.04 on a Standard_B1s, SSH-key login only. Five: The vm_id output is the resource ID the next lab's alert targets.

## S014 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S015 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
