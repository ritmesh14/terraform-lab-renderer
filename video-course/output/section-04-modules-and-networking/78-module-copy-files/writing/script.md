# Computed Inputs into a Module

## S001 — TITLE

Lab seventy-eight passes something computed into a module: a cloud-init config, base64-encoded on the spot, lands inside the stack module's custom_data — and the VM writes files at first boot.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: HCL heredocs build multi-line strings. Two: base64encode at the call site. Three: The module treats custom_data as optional. Four: Boot-time, not apply-time.

## S003 — CONCEPTWhere this lab fits

Lab seventy-seven called the stack module with plain values. Real calls mix literals and computed expressions — and the module contract decides what form each input expects. Here the contract says custom_data is base64, so the caller computes it with base64encode. The alignment principle again: the caller provides the value in the shape the module declares.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 78-module-copy-files under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/78-module-copy-files-resource-flow.svg]
The root builds the cloud-init YAML in a locals block — written once, referenced by name. The call passes it through base64encode — computed at the call site, matching the module's contract. Inside, the VM receives it as var.custom_data — Azure hands it to cloud-init at first boot, and /etc/motd appears.

## S006 — CODE
[main.tf lines 22-41]
The SSH key variable, as in lab seventy-seven. A heredoc holds the whole cloud-config: write_files puts a message at /etc/motd, runcmd logs the boot.

## S007 — CODE
[main.tf lines 43-56]
The stack call — plus custom_data, base64-encoded right here in the block. The output flows back as always.

## S008 — CODE
[../../modules/vm-stack/main.tf lines 51-55]
On the module side, custom_data is an optional input — default null, so callers that don't pass it skip cloud-init entirely.

## S009 — CODE
[../../modules/vm-stack/main.tf lines 129-137]
And the VM consumes it as plain var.custom_data — the base64 form goes straight to Azure.

## S010 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 7 to add.

## S011 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Forgetting the base64 custom_data must be base64 — passing raw YAML means Azure receives bytes it can't decode and the boot silently skips your config. Two: Heredoc indentation with the dash form, the closing EOT must sit at the start of its line — indentation errors leak spaces into every file cloud-init writes. Three: Expecting files on every apply cloud-init runs once, at FIRST boot — re-applying the same config changes nothing on a running VM.

## S012 — RECAP

Quick recap — One: Heredocs build multi-line cloud-init configs. Two: base64encode happens at the call site, matching the contract. Three: The module's custom_data is optional — default null. Four: The VM consumes it as var.custom_data. Five: Cloud-init runs once, at first boot.

## S013 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S014 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
