# ITMS 544 Cloud Security, Lab02: Submission (Section 18 Checklist)

**Lab:** Identity Management as Code with Terraform (public and private subnets, one EC2 server per microservice, Cognito JWT sign in)
**Region:** us-east-2 (alerts in us-east-1)

> All numbers and outputs below come from my own run in account 068022899778 on 2026-11-28.

---

## Bugs found and fixed before deployment

The Lab02 code was handed out with bugs on purpose. All 177 tests passed on the original code, so the tests did not show these bugs. I found bugs 1 to 5 by reading the code, and bugs 6 and 7 when `terraform plan` failed on them. All seven were fixed before the successful `terraform apply`. I also added three regression tests. Each one fails on the original code and passes on the fixed code (180 tests in total now).

| # | File | Bug | Effect if not fixed | Fix |
|---|------|-----|---------------------|-----|
| 1 | `terraform/policies/Nimbus-RequireMFA.json.tftpl` | Stray spaces inside tokens: `iam:EnableMFADe vice` (twice), `s ts:GetSessionToken`, `mfa/$$ {aws:username}` | IAM rejects the policy (`MalformedPolicyDocument`), so `terraform apply` fails. Even if accepted, the MFA ARN would be wrong and new users could never enrol MFA. | Rewrote the file with correct actions and `$${aws:username}` |
| 2 | `terraform/policies/SecurityTeam-IAMAudit.json.tftpl` | `iam:SimulateP rincipalPolicy`, and `$ {account_id}` (the space stops Terraform from filling it in) | Invalid action, and an ARN with a literal `$ {account_id}`. `terraform apply` fails. | Rewrote the file |
| 3 | `terraform/policies/TechTeam-DevScoped.json.tftpl` | `iam:Atta chUserPolicy`, `iam:Put RolePolicy`, `arn:aws:lambda:* :*:...` | Invalid policy, so `terraform apply` fails. Even if accepted, the privilege escalation deny would not match the real actions. | Rewrote the file |
| 4 | `terraform/templates/service.sh.tftpl` | gunicorn started without `--capture-output` | `log_event()` prints JSON to stdout, which stays in the journal. The CloudWatch agent only ships `access.log` and `error.log`, so `/lab02/app` never receives `login_failed`, `onboarded` or `jwt_rejected`. Part H4 and `investigate.sh` show nothing. | Added `--capture-output`, so stdout goes into `error.log`, which is shipped |
| 5 | `app/common/nimbus.py` (`get_json`) | Only `NoSuchKey` or `404` counted as "not found" | The service roles have `s3:ListBucket` only with an `s3:prefix` condition. A GetObject request carries no prefix, so for a missing key S3 answers **AccessDenied (403)** instead of 404. Onboarding a new user (whose registry record does not exist yet) would crash with a 500 error. | On a 403, check with `list_objects_v2(Prefix=key)`, which does carry the prefix. Return `None` if the key is absent, and raise the error if the key exists. |
| 6 | `terraform/modules/secure_bucket/main.tf` (`extra_statements`) | `var.extra_policy_json == "" ? [] : jsondecode(...).Statement`: the two branches have different types (an empty tuple and a tuple of 3 objects) | `terraform plan` fails with "Inconsistent conditional result types" | Decode in both cases: `jsondecode(var.extra_policy_json == "" ? "{\"Statement\":[]}" : var.extra_policy_json).Statement` |
| 7 | `terraform/modules/secure_bucket/main.tf` (`aws_s3_bucket_logging`) | `count = var.log_bucket == null ? 0 : 1`, where `log_bucket` is `module.log_bucket.id`, a bucket that does not exist yet | `terraform plan` fails with "Invalid count argument": a count must be known at plan time | Added a plain bool variable `access_logging` (set to `true` in `storage.tf`) and use `count = var.access_logging ? 1 : 0` |

New tests: `test_policy_strings_have_no_stray_spaces`, `test_app_logs_reach_the_cloudwatch_agent` and `test_missing_registry_key_behind_a_prefix_only_listbucket_grant_is_none`.

---

## Part B: Remote Terraform State

**Q1. State is a secret.**
Terraform must record the current value of every attribute it manages, so that the next `plan` can compare the real world with what it built. That includes values it generated itself. Three secrets in this lab's state are:
1. The **Cognito admin password** (`random_password.admin`). Terraform generated it and must keep it to give it to `aws_cognito_user.admin` and to the `admin_password` output.
2. The **internal service token** (current and previous) and the **Flask cookie signing key** (`random_password.token_*`, `random_password.flask_key`). They are written to SSM, and Terraform keeps them to detect drift and to avoid creating new random values on every run.
3. The **private keys of the internal CA and of every service** (`tls_private_key.ca`, `tls_private_key.service[*]`). The `tls` provider creates keys only in state, and Terraform needs the CA key every time it signs or renews a service certificate.

The bootstrap configuration gives the state bucket these protections. Block Public Access has all four switches on, and `BucketOwnerEnforced` turns ACLs off. Encryption at rest is SSE-S3 (AES256) with a bucket key. Versioning is on, so any earlier state can be recovered. A bucket policy denies any request that is not sent over TLS (`aws:SecureTransport = false`). A lifecycle rule removes old versions after 30 days and incomplete uploads after one day. `.gitignore` keeps `*.tfstate`, `tfplan` and `terraform.tfvars` out of git. The backend also sets `encrypt = true`.

`use_lockfile = true` makes Terraform write a lock object (`lab02/terraform.tfstate.tflock`) next to the state with a conditional write before any operation that changes state. A second `plan`, `apply` or `destroy` started at the same time fails with "Error acquiring the state lock" instead of running. This prevents two runs from writing the state at once, which could corrupt it or lose resources. Since Terraform 1.10 this works without a DynamoDB table.

---

## Part C: The Two Tier Network

**Q2. What makes a subnet private?**
The route table decides it, not the subnet itself. In `network.tf`, `aws_route.public_internet` sends `0.0.0.0/0` to `aws_internet_gateway.igw.id` in `aws_route_table.public`. `aws_route_table_association.this` attaches `public_a` (where `public = true` in `locals.tf`) to that table, which makes it public. `aws_route_table.private` has **no** internet gateway route. Its only default route is `aws_route.private_via_nat`, where `destination_cidr_block = "0.0.0.0/0"` goes to `network_interface_id = module.nat.primary_network_interface_id`. The same association attaches `private_a` (`public = false`) to that table, which makes it private. `map_public_ip_on_launch = false` on every subnet means no instance gets a public address by accident.

If someone added an internet gateway route to the private table, the private services would still have no public IP. Their outbound traffic would go to the IGW and be dropped, because an IGW only translates addresses for instances that have a public IP. So they would lose the NAT path and could no longer reach IAM, SSM or PyPI. More importantly, the subnet would become public by definition: the next instance launched there with a public IP (or an attached Elastic IP) would be directly reachable from the internet, and the only remaining protections would be the security groups and NACLs.

The lab uses a **NAT instance** because IAM has no VPC endpoint, so the onboarding, offboarding and dashboard services need some path to the internet, and a t3.micro is in the Free Tier. A **managed NAT gateway** costs about $0.045 per hour plus per-GB processing (about $32 a month). AWS manages it, it is highly available within its AZ and scales automatically, but you cannot filter traffic on it. The NAT instance is cheap and lets us add an iptables policy (forward only TCP 443, default DROP). In exchange we own its patching, it is a single point of failure, it is a server that can be attacked, and its bandwidth is limited. **Interface endpoints** (PrivateLink) keep traffic on the AWS network and support endpoint policies, which is a stronger security posture. They cost about $0.01 per hour per AZ per endpoint plus data charges. You would need several of them (SSM, SSM Messages, EC2 Messages, Logs, STS), and even then IAM has no endpoint at all. So interface endpoints are the most secure option but not free, and they cannot fully replace the NAT in this design.

**Q3. Two firewalls.**
NACL rules are evaluated in order and the first match wins. Rule 100 allows only `admin_cidr` on 8443. Without rule 105, a packet from any other address to port 8443 would fall through to **rule 120**, which allows TCP 1024–65535 from `0.0.0.0/0` (needed for replies), and 8443 is inside that range. Rule 105 explicitly denies 8443 to everyone else before rule 120 is reached, so the broad reply rule cannot open the console by accident.

NACLs are **stateless**: each packet is judged on its own, and a reply is not linked to its request. Replies from the internet to the NAT, from AWS APIs to the web server, and from private services to the web server all arrive on random ephemeral ports, so they need their own inbound and outbound rules (rule 120 and the egress 1024–65535 rules). **Security groups are stateful**: once a connection is allowed in one direction, its return traffic is allowed automatically, so no reply rule is needed.

Something only a NACL can do is an **explicit deny** (for example block one abusive IP or a whole range for a subnet, like rule 105). Something only a security group can do is reference **another security group** as the source (`referenced_security_group_id = aws_security_group.web.id`), so access follows an identity ("instances in the web group") instead of an IP range. It also applies per instance (per ENI), not per subnet.

---

## Part D: Identity as Code

**Q4. One server, one role.**
When several services share one role, compromising **any** of them (an SSRF in the web server, a bug in the dashboard) gives the attacker the **union** of all their permissions. The internet-facing web server would suddenly be able to create IAM users or attach the Deny All policy. CloudTrail also could not tell which service made a call. With one role per instance, the blast radius of each compromise is limited to that service's least privilege policy. In this lab the web role cannot call IAM, S3 data or Cognito at all, and every API call in CloudTrail names the role that made it (`nimbus-onboarding-svc` and so on).

In `svc-onboarding.json.tftpl`, the `AttachOnlyTheMFAGuardPolicy` statement allows `iam:AttachUserPolicy` only with the condition:
```json
"Condition": { "ArnEquals": { "iam:PolicyARN": "arn:aws:iam::${account_id}:policy/nimbus/Nimbus-RequireMFA" } }
```
Attaching `arn:aws:iam::aws:policy/AdministratorAccess` does not match, so it is an implicit deny. (The Part D simulation shows `implicitDeny` for AdministratorAccess and `allowed` for Nimbus-RequireMFA.) The resource is also limited to `user/nimbus/*`.

A service that can create users could still escalate if its policy were careless. For example:
- `iam:CreateAccessKey` or `iam:CreateLoginProfile` on `*` would let it take over an existing admin user, including the lab user.
- `iam:AddUserToGroup` without the `group/nimbus/*` resource limit would let it add its own new user to an admin group.
- `iam:PutUserPolicy` or `iam:CreatePolicyVersion` would let it write an inline `Allow *:*` policy instead of attaching a managed one.
- `iam:PassRole` combined with `ec2:RunInstances` would let it pass a stronger role to a new instance.

---

## Part E: Secrets and Mutual TLS

**Q5. Layers between services.**

| Layer | Stops | Does not stop |
|-------|-------|---------------|
| **Network rules** (SG plus NACL: only the web SG or web subnet can reach 5001–5003) | A scan or direct connection from the internet, or from any other instance in the VPC (for example a compromised NAT) to the service port | An attacker who already runs code **on the web server**, because their traffic comes from the allowed SG and subnet |
| **Mutual TLS** (`--cert-reqs 2`, CA-signed client certificate) | Any caller without a certificate signed by our CA, even on an allowed path. It also stops a man-in-the-middle, because the web server checks the service certificate and its IP SAN. | A thief who has stolen a valid certificate and key (for example from `/etc/nimbus/tls` on the web host) |
| **Internal token** (`X-Internal-Token`, constant-time compare, current or previous) | A caller who has a valid certificate (for example a different service, or a leaked cert) but does not know the shared secret | Anyone who can read SSM `/nimbus/internal-token/current` or the web server's memory, and replay attacks inside the token's validity window |
| **Admin JWT** (Cognito, RS256, issuer, client_id, `admins` group, expiry) | A compromised web server or service calling the APIs **with no admin signed in**, plus forged, expired, ID-type or wrong-pool tokens. Every action needs a real, MFA-authenticated admin. | Use of a stolen, still-valid access token within its 30 minutes, and a malicious signed-in admin |

The certificates live only **72 hours** because there is no revocation (no CRL or OCSP) in this small private CA. A short lifetime is the revocation mechanism: a key that leaks becomes useless within three days, without anyone having to notice the leak. It also matches the lab's lifetime (servers terminate after 5 hours), and it forces renewal to be automated. Here that happens by running `terraform apply` again, which issues new certificates and replaces the servers.

**Q6 (explore). Where should secrets live?**

| | SSM Parameter Store (SecureString) | AWS Secrets Manager | HashiCorp Vault |
|---|---|---|---|
| **Rotation** | None built in. You rotate by script (this lab's `rotate_token.sh` keeps current and previous). | Built-in managed rotation (Lambda, with native support for RDS, Redshift and DocumentDB), staging labels `AWSCURRENT` and `AWSPREVIOUS` | Dynamic secrets: credentials created on demand with a lease and revoked automatically. Plus static rotation. |
| **Cost** | Standard tier is free (up to 10,000 parameters, 4 KB). Advanced tier is $0.05 per parameter per month. Plus KMS Decrypt calls. | $0.40 per secret per month plus $0.05 per 10,000 API calls | Open source is free but you run it yourself (HA cluster, storage, unsealing). HCP or Enterprise is licensed. |
| **Auditing** | CloudTrail records every GetParameter call. KMS Decrypt is logged too. | CloudTrail on every GetSecretValue. Integrates with Config and Security Hub. | Its own audit devices log every request (HMAC-hashed). Works the same in every cloud. |
| **Access control** | IAM policies per parameter path (this lab uses `/nimbus/tls/<service>/*`) plus the KMS key policy | IAM plus **resource policies** on each secret. Cross-account sharing and multi-region replicas. | Vault policies (path ACLs) with many auth methods (AWS IAM, Kubernetes, OIDC). Separate from cloud IAM. |

Even though the values live in SSM, **Terraform generated them**, so they are also stored in clear text in the state file (`random_password.*.result`, `tls_private_key.*.private_key_pem`, the `value` of every `aws_ssm_parameter`). Anyone who can read the state bucket or a `tfplan` file has every secret, which bypasses the per-path IAM limits completely. Two ways to avoid that:
1. **Do not let Terraform know the value.** Create the parameter with a placeholder and `ignore_changes = [value]`, then let an out-of-band step set the real value: a rotation script (like `rotate_token.sh`), Secrets Manager managed rotation with `manage_master_user_password` for RDS, or the instance generating its own key and requesting a certificate (as the web server already does for its browser certificate).
2. **Use ephemeral values and write-only arguments** (ephemeral resources need Terraform 1.10 or later, write-only arguments need 1.11 or later). An `ephemeral "random_password"` combined with a write-only argument such as `value_wo` and `value_wo_version` on `aws_ssm_parameter` (in recent AWS provider versions) sends the secret to AWS without ever writing it to state or plan files. (Alternatively, use Vault dynamic secrets so nothing long-lived exists to store.)

---

## Part F: Cognito and JWT

**Q7. Anatomy of a JWT.**
Decoding my access token in H3 showed three base64url parts separated by dots:
1. **Header**: `{'kid': 'LlQxzNwYdcmHaK4DAL6oacLom3aZmLOmyggwjq0EYQc=', 'alg': 'RS256'}`. It names the signing key and the algorithm.
2. **Payload (claims)**: my token decoded to `{'cognito:groups': ['admins'], 'iss': 'https://cognito-idp.us-east-2.amazonaws.com/us-east-2_ErFUkjEWd', 'client_id': '5hcp58akp52l0ut47isminmbkb', 'token_use': 'access', 'exp': 1795903777, 'username': 'admin'}`, plus `iat`, `sub`, `auth_time` and `jti`.
3. **Signature**: RS256 over `header.payload`, made with Cognito's private key.

**None of the parts is encrypted.** The header and payload are only encoded, so anyone holding the token can read them, which is exactly what the H3 script did. The genuine token verified (`genuine token verifies for: admin`). The signature only provides integrity: when I changed `username` to `mallory`, the forged token was refused with `InvalidSignatureError`.

`verify_jwt` checks, in order:
1. Cognito is configured (it fails closed otherwise) and the token has three parts.
2. The signing key is looked up by `kid` in the pool's JWKS.
3. The **algorithm is in the fixed list `["RS256"]`**.
4. The **signature** is valid.
5. The **issuer** equals our pool's URL.
6. `exp`, `iat`, `iss` and `sub` are **required**, and the token has **not expired**.
7. `token_use == "access"`.
8. `client_id` equals our app client.
9. `cognito:groups` contains `admins`.

Two of these checks and what they prevent:
- **Fixed algorithm list.** This stops the `alg: none` attack (an unsigned token treated as valid) and the RS256-to-HS256 confusion attack, where an attacker signs with HMAC using the public RSA key as the secret. If the library trusted the header's `alg`, a forged admin token would verify.
- **Issuer and client_id.** This stops tokens from **another** Cognito pool or another app from being accepted. Anyone can create their own pool, make themselves a member of an `admins` group and get a perfectly valid RS256 token. Only the `iss` and `client_id` checks bind the token to *our* pool and *our* console.

(Also: the `token_use` check stops an ID token from being used as an access token, `exp` stops replay of old tokens, and the group check stops a valid non-admin pool user.)

**Q8 (explore). The limits of a bearer token.**
A JWT is verified **offline**. Each service checks the signature and the claims locally, without asking Cognito. That makes it fast and lets the private services verify it themselves, but it means that disabling the admin, signing them out globally or revoking the refresh token does **not** invalidate an access token that has already been issued. Whoever holds it (the admin, or a thief who stole the cookie) can keep using it until `exp`. This is the revocation problem of bearer tokens: possession equals authority, and nothing in the token ties it to a device or checks status. The **30 minute lifetime** limits the window: a stolen or orphaned token works for at most 30 minutes. In this lab the refresh flow is not even enabled, so after 30 minutes the admin must sign in again with password and MFA. Fuller mitigations are shorter lifetimes, `GlobalSignOut` and `RevokeToken` together with checking the `jti` or `origin_jti` against a deny list (or Cognito's token revocation, which applies to tokens checked through Cognito's endpoints), and sender-constrained tokens (DPoP or mTLS-bound).

**USER_PASSWORD_AUTH** (this lab): the web console receives the admin's plain-text password (over TLS) and forwards it to Cognito. It is simple and needs no redirect setup, but the application handles the password, so a compromised web server can harvest it. It needs our own lockout code, and it cannot use federation (SSO), passkeys or Cognito's managed login security features.

**Authorization code flow with PKCE using the Cognito hosted UI (managed login)**: the browser is redirected to Cognito's own sign-in page. The password and MFA code are entered **only at Cognito**. The app receives a one-time code, which it exchanges for tokens together with the PKCE `code_verifier`, so an intercepted code is useless. The app never sees the password. It supports SAML or OIDC federation with the company identity provider, passkeys and WebAuthn, and it follows the OAuth 2.0 best current practice.

In **production I would use the authorization code flow with PKCE and the hosted UI.** It keeps credentials out of our code, reduces what an attacker gains by compromising the web tier, and enables SSO and phishing-resistant MFA. USER_PASSWORD_AUTH is acceptable for a lab because it is easy to follow and needs no domain or callback configuration.

---

## Part G: Plan, Apply and Drift

**Q9. Plan, drift and immutable servers.**
`terraform state list | wc -l` printed **169** after the apply. That is **163 managed resources** plus **6 data sources** (caller identity, AZs, the AMI parameter, the free-tier instance types, the archive file and the SNS policy document). The apply took two runs in my account. The first one created most of the resources but stopped with `EntityAlreadyExists` for 3 groups, 5 policies and 4 roles, because Lab01 had left resources with the same names (IAM names must be unique within an account). I deleted the Lab01 leftovers and ran `plan` and `apply` again. The second run reported **Apply complete! Resources: 40 added, 0 changed, 0 destroyed**, because Terraform only creates what is missing from its state. The largest groups were the IAM roles, policies, profiles and attachments (36), the network ACL rules (14), the TLS objects (14), the security group rules (14) and the SSM parameters (12).

The plan symbols mean:
- **`+`** create a new resource.
- **`~`** update in place. The resource is kept and an attribute is changed through the API.
- **`-/+`** destroy and then create a replacement, because the change affects an attribute that cannot be updated in place (marked `# forces replacement`). `+/-` means create before destroy.
- (`-` destroy.)

**Changing one line of application code replaces the servers.** `archive_file` zips `app/` again and the SHA-256 changes, so the S3 object key changes (`app/<sha>.zip`), and both the key and the hash are written into each instance's `user_data`. `user_data_replace_on_change = true` in the instance module turns a changed user data into a replacement (`-/+`) instead of an in-place change. This is immutable infrastructure: servers are never patched by hand, every server is built from a known, hash-verified artifact, configuration drift on the hosts cannot build up, and rollback means applying the previous version.

**How Terraform found the G7 hand edit:** on every `plan`, Terraform **refreshes** each resource in the state by reading it from AWS (here `DescribeSecurityGroupRules` for `aws_vpc_security_group_ingress_rule.web_console`, whose ID is in state). It compared the real `cidr_ipv4 = 0.0.0.0/0` with the configuration's `admin_cidr` and showed `~ cidr_ipv4 = "0.0.0.0/0" -> "73.208.67.76/32"`. `apply` put it back.

A rule that someone **adds** by hand would not show up, because Terraform only refreshes objects whose IDs are in its state. The lab manages each rule as a separate `aws_vpc_security_group_ingress_rule` resource and not as the full rule set of the group, so a new, unknown rule ID is simply not something Terraform owns or looks at. Detecting additions needs other tools: AWS Config rules (`restricted-common-ports`, `vpc-sg-open-only-to-authorized-ports`), EventBridge alerts on `AuthorizeSecurityGroupIngress`, or managing the whole group's rules in one place (inline rules) so that extra rules appear as drift.

---

## Part H: Security Experiments

**Q10 (explore). Prove it, then reflect.**
From the Session Manager shell on the web server (H2), calling `https://10.20.11.11:5003/api/employees`:

| Request | Result | Layer that decided |
|---|---|---|
| 1. No client certificate | **`000`** (no HTTP status: the TLS handshake failed) | **Mutual TLS.** gunicorn with `--cert-reqs 2` aborted the handshake because no client certificate was presented. The request never reached Flask. |
| 2. Certificate, no internal token | **`401`** | **Internal token.** TLS passed, and `require_internal_token` found no matching `X-Internal-Token` and logged `internal_auth_rejected` |
| 3. Certificate and token, no JWT | **`401`** | **Admin JWT.** The token matched, then `cognito_auth.verify_jwt("")` raised `malformed token` and `jwt_rejected` was logged |
| `aws iam list-users` | **AccessDenied**: `assumed-role/nimbus-web-svc/i-0ebdd6560ceac4876 is not authorized to perform: iam:ListUsers ... because no identity-based policy allows the iam:ListUsers action` | **IAM least privilege.** The web role has no IAM permissions |
| `aws s3 ls` | **AccessDenied**: `not authorized to perform: s3:ListAllMyBuckets because no VPC endpoint policy allows the s3:ListAllMyBuckets action` | **The S3 gateway endpoint policy** refused it first, because the request left through the endpoint and the endpoint only allows Get, Put and List on our two buckets. The web role's IAM policy does not allow ListAllMyBuckets either, so two independent layers say no. |
| Metadata without a token | **`401`** | **IMDSv2** (`http_tokens = required`). A plain GET is refused. A PUT for a session token is needed first. |

(Before these, the network layer had already proved itself in H1: ports 22, 5001 and 8080 timed out from my container, and the flow log showed `REJECT` records for them.)

**What IMDSv2 with hop limit 1 protects against.** The classic attack is **SSRF** (server-side request forgery). A web bug that makes the server fetch an attacker-supplied URL could fetch `http://169.254.169.254/latest/meta-data/iam/security-credentials/<role>` and steal the role's temporary keys (the Capital One 2019 breach). IMDSv2 requires a session token obtained by an HTTP **PUT** with a custom header. Typical SSRF primitives can only send a GET and cannot set custom headers. IMDSv2 also rejects any token request that carries an `X-Forwarded-For` header, so open or reverse proxies cannot relay it. **Hop limit 1** sets the IP TTL of the token response to 1, so the response cannot travel past the instance itself. A container, a forwarded connection or anything one network hop behind the instance (for example traffic routed through the NAT) cannot get a token. Only processes on the host can.

**What Session Manager records that SSH does not.** Each session is an API call (`ssm:StartSession`) authorised by **IAM** (who, on which instance, with MFA if required) and logged in **CloudTrail** with the IAM identity, the time, the source IP and the session ID. Session Manager can also log the **full session transcript** (every command and its output) to CloudWatch Logs or S3, encrypted with KMS, and can limit sessions by tags, run them as a named OS user and set idle timeouts. SSH only authenticates a key that may be shared or copied. Its logs (`/var/log/secure`) show only a login from an IP with a key fingerprint, live on the very host an attacker can wipe, and do not record what was typed. SSH also needs port 22 open and keys to manage, which this lab has neither of.

---

## References
1. HashiCorp: Sensitive data in state. https://developer.hashicorp.com/terraform/language/state/sensitive-data
2. HashiCorp: S3 backend, state locking with `use_lockfile`. https://developer.hashicorp.com/terraform/language/backend/s3
3. HashiCorp: Ephemeral values and write-only arguments. https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only
4. AWS: Secrets Manager pricing. https://aws.amazon.com/secrets-manager/pricing/
5. AWS: Systems Manager Parameter Store tiers and pricing. https://aws.amazon.com/systems-manager/pricing/
6. AWS: Rotate Secrets Manager secrets. https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html
7. HashiCorp Vault: Dynamic secrets and audit devices. https://developer.hashicorp.com/vault/docs/secrets and https://developer.hashicorp.com/vault/docs/audit
8. AWS: Verifying a Cognito JSON Web Token. https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html
9. AWS: Revoking tokens in Cognito. https://docs.aws.amazon.com/cognito/latest/developerguide/token-revocation.html
10. RFC 7519 (JWT), RFC 7636 (PKCE), RFC 9700 (OAuth 2.0 Security Best Current Practice). https://www.rfc-editor.org/rfc/rfc7519, https://www.rfc-editor.org/rfc/rfc7636, https://www.rfc-editor.org/rfc/rfc9700
11. AWS: Use IMDSv2. https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html
12. AWS: Logging session activity in Session Manager. https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging.html
13. AWS: Network ACLs and security groups. https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html
14. AWS: NAT gateway pricing and NAT instances. https://aws.amazon.com/vpc/pricing/ and https://docs.aws.amazon.com/vpc/latest/userguide/VPC_NAT_Instance.html
