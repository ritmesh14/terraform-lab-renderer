# Activity Log Alerts: Catching Events

## S001 — TITLE

When someone deletes a resource group in your subscription, you want to know. Lab one hundred twelve watches the activity log — the subscription's control-plane record — and pushes a webhook the moment a deletion happens.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Activity-log alerts fire on events. Two: The subscription is the scope. Three: criteria match the log entry. Four: An action group holds the receivers.

## S003 — CONCEPTWhere this lab fits

The last lab streamed a resource's logs into a workspace — that's the record. Alerting reads the record from the other end. And where the metric alerts you saw earlier in the course watch NUMBERS over time, an activity log alert watches EVENTS: operations that happened on the control plane. Someone deleting a resource group is an event. This lab catches it.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 112-activity-log-alert under Section five, Operations and landing zones, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/112-activity-log-alert-resource-flow.svg]
Control-plane events live at the subscription scope — the data source reads the one Terraform is signed into. The alert rule watches the whole subscription, matching Administrative-category resource-group deletions at Critical level. On a match, the action group is the notification channel that gets pinged. And the webhook receiver POSTs the JSON alert payload to your endpoint — Slack, Teams, or any receiver you point it at.

## S006 — CODE
[main.tf lines 19-34]
The webhook endpoint, from terraform dot tfvars — marked sensitive, because webhook URLs usually carry a secret token. A data source for the subscription Terraform is signed into — activity-log alerts are subscription-scoped, because that's where the events live. And the resource group holding the alerting pieces.

## S007 — CODE
[main.tf lines 36-47]
The action group — the notification channel. Where the earlier alerting lab sent email, this one posts to a webhook. short_name is capped at twelve characters; it shows up in texts and push notifications. The receiver: a webhook. When it fires, Azure POSTs the whole JSON alert payload to var dot webhook_url.

## S008 — CODE
[main.tf lines 49-77]
The alert itself. Location is the literal string global — the activity log is a global service. And scopes: the whole subscription, via the data source. The criteria must match the log entry exactly: category Administrative — control-plane writes and deletes — operation_name set to the exact ARM operation for deleting a resource group, and level Critical, because deletions are logged as Critical. On a match, the action block notifies the action group. And the action group's id is an output — so future alerts can reuse the same webhook channel.

## S009 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 3 to add.

## S010 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: A fuzzy operation_name criteria match the activity log entry EXACTLY — the long Microsoft-dot-Resources string is an ARM operation id, not a friendly name. One wrong word and the alert never fires. Two: Putting a region in location the activity log is a global service — location is the literal string global. A region name here is wrong at best and rejected at worst. Three: Forgetting the URL is a secret webhook URLs carry tokens that let anyone POST as you — sensitive keeps the value out of logs and outputs, but like every variable it still lives in state.

## S011 — RECAP

Quick recap — One: Activity-log alerts fire on control-plane events, not metric values. Two: The data source supplies the subscription id — events live at that scope. Three: criteria line up category, operation_name, and level. Four: The action group holds the webhook receiver. Five: location is "global" — the activity log is a global service.

## S012 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S013 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
