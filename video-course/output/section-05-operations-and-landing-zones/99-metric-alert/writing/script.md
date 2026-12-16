# A Metric Alert: Who and When

## S001 — TITLE

A VM sits there at ninety-five percent CPU and nobody notices — unless you told Azure who to email. Lab ninety-nine wires the two halves of an alert: an action group that answers WHO, and a metric alert that answers WHEN.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: An action group answers WHO. Two: A metric alert answers WHEN. Three: scopes takes a resource ID. Four: PT5M is an ISO duration.

## S003 — CONCEPTWhere this lab fits

Section five is the operating section: lab ninety-eight stood up the workload, and now the real work begins — point Azure Monitor at that VM and declare what bad looks like. Note the design choice up front: the alert lives in its OWN resource group, separate from the VM it watches — the watcher can outlive the watched.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 99-metric-alert under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/99-metric-alert-resource-flow.svg]
The workload from lab ninety-eight — its Percentage CPU metric is the signal we watch, and the VM is named by its full resource ID. The metric alert reads that metric and asks one question: is average CPU over eighty, for a whole five-minute window? When the answer is yes, the action block hands off to the action group — the alert decides when, the group decides who. And the group's email receiver sends the message to the on-call address you passed in.

## S006 — CODE
[main.tf lines 1-13]
Two plain string variables: the VM's full resource ID — lab ninety-eight's vm_id output — and the on-call email address. The monitoring pieces get their own resource group — rg-alert, kept separate from the VM they watch.

## S007 — CODE
[main.tf lines 15-26]
The action group — WHO gets told. The short_name, cpualert, is what appears in the notification itself. One email receiver named oncall, pointed at your variable. The same block can also hold SMS, webhook, and Logic App receivers.

## S008 — CODE
[main.tf lines 28-58]
The metric alert — WHEN to tell. scopes is a LIST of resource IDs, and severity two means warning: zero is critical, four is verbose. The criteria block is the trigger sentence: the Percentage CPU metric — spaces included, exact name — averaged, greater than, eighty. The window: PT5M, an ISO-8601 duration — the condition must hold for five full minutes. And the action block wires this alert to the group by ID.

## S009 — CODE
[main.tf lines 60-61]
The output hands back the action group's ID — so other alerts, and other pipelines, can reuse the same who without rebuilding it.

## S010 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 3 to add.

## S011 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Pointing scopes at a name scopes takes full resource IDs — the string lab ninety-eight exported as vm_id. A bare resource name is rejected before anything runs. Two: Misspelling the metric metric_name is the exact string Percentage CPU, spaces included — wrong casing or a typo fails when Azure tries to resolve the rule. Three: Expecting instant alerts a five-minute window plus Azure's evaluation cycle means the alert lags reality — a brief CPU spike can fire nothing at all.

## S012 — RECAP

Quick recap — One: The action group answers who; the metric alert answers when. Two: scopes points at the VM by its full resource ID. Three: criteria: Percentage CPU, Average, GreaterThan eighty. Four: window_size PT5M — the condition must persist. Five: The alert lives in its own resource group, so it can outlive the VM.

## S013 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S014 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
