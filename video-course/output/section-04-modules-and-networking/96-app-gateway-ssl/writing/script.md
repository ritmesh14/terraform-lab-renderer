# HTTPS the Secure Way: Key Vault + Identity

## S001 — TITLE

The certificate in this lab is never in the repository — Key Vault generates it, stores it, and the gateway's own identity fetches it at creation. Lab ninety-six is HTTPS on the Application Gateway, done the secure way.

## S002 — CONCEPTWhat you'll learn

Here's what you'll learn in this lesson. One: Key Vault generates the cert. Two: A user-assigned identity reads it. Three: ssl_certificate is a reference. Four: TLS ends at the gateway.

## S003 — CONCEPTWhere this lab fits

Labs eighty-six, eighty-seven, and ninety-five all listened on plain HTTP. Production needs HTTPS — and the safest pattern keeps the certificate out of your code entirely: Key Vault holds it, an identity grants the gateway access, and the gateway terminates TLS on behalf of the backend. The cert here is self-signed, so browsers will warn — the mechanics are what matter.

## S004 — CONCEPTWhere to find this lab

Everything for this lesson lives in the course GitHub repository — link in the description. The lab folder is 96-app-gateway-ssl under Section four, Modules and networking, and the files you'll see on screen are exactly the ones you'll open if you follow along.

## S005 — DIAGRAM: How the pieces connect
[Diagram: assets/diagrams/96-app-gateway-ssl-resource-flow.svg]
The browser connects over HTTPS — TLS on port four forty-three. The gateway presents a certificate it doesn't hold as a file — its user-assigned identity is how it proves itself to the vault. Key Vault generated that cert itself — issuer Self, stored as PFX. The repository and the Terraform code never contain the certificate material. TLS terminates at the gateway — the nginx backend still speaks plain HTTP on eighty.

## S006 — CODE
[main.tf lines 52-77]
A stateful random string suffixes the vault name — Key Vault names are globally unique, and a state-saved value keeps every plan stable instead of replacing the vault each run. The vault: standard SKU, soft delete for seven days, tenant from the client-config data source — and a name built from the random suffix.

## S007 — CODE
[main.tf lines 79-103]
Two access policies. First, you — the current user, looked up by the client-config data source — with full manage permissions, because Terraform needs them to create the certificate. Second, a user-assigned identity for the gateway itself, granted Get — and only Get — on secrets and certificates. Least privilege: the gateway can read the cert and nothing else.

## S008 — CODE
[main.tf lines 105-134]
The certificate resource contains no certificate — it holds a policy. Key Vault itself is the issuer: name Self. Two-thousand-forty-eight-bit RSA, exportable, wrapped as PFX — the format the gateway expects, with a subject and a year of validity. And the depends_on matters: the vault's access policy for the current user must exist before Terraform asks the vault to mint a certificate, or creation fails with a permissions error.

## S009 — CODE
[main.tf lines 202-241]
The gateway is v2 again — and now it carries an identity: UserAssigned, pointing at the identity we granted Get. The listener port is four forty-three this time, and the ssl_certificate block is the whole trick: no cert data, just key_vault_secret_id — the reference to the vault secret. Terraform passes a pointer; the gateway's identity does the reading.

## S010 — CODE
[main.tf lines 256-272]
The listener flips to protocol Https and names the certificate to present — cert, matching the ssl_certificate block's name. The routing rule is Basic — one listener, one pool, no path map this time. TLS ends here; the pool is the nginx backend over plain HTTP.

## S011 — TERMINAL

Here's the illustrative terraform plan output — the shape you'll see when you run it yourself. The line to notice is Plan: 14 to add.

## S012 — CONCEPTCommon pitfalls

Here are the pitfalls in this lab. One: Skipping the depends_on on the cert Terraform may reach certificate creation before your access policy exists — the vault answers forbidden and the apply fails. Two: Expecting a green padlock issuer Self means self-signed — every browser warns. The pattern is production-right; only the issuer changes for a real CA cert. Three: Forgetting the identity ssl_certificate with key_vault_secret_id fails at gateway creation if the identity can't read the vault — the Get policy is not optional.

## S013 — RECAP

Quick recap — One: Key Vault generates and stores the self-signed PFX. Two: A user-assigned identity gives the gateway Get on the cert secret. Three: ssl_certificate passes a key_vault_secret_id — never cert material. Four: The HTTPS listener presents the cert on port 443. Five: TLS terminates at the gateway; the backend stays HTTP.

## S014 — NEXT

Now that we understand how this Terraform configuration works, in the next part of this video, we'll move to a real-world demo and deploy it in Microsoft Azure.

## S015 — CONCEPTThanks for watching

Thanks for watching If this helped the full lab along with every lab in this course is in the GitHub repository linked in the description below
