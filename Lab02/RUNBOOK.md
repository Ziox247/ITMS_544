# Lab02 Runbook: copy, paste, done

Run everything inside your Step 03 container (`my-ubuntu`). It must have the AWS CLI logged in as your **IAM lab user**.
Paste one block at a time. Lines starting with `#` are comments.

---

## 0. Get the fixed code into the container

On your laptop, copy the fixed `Lab02_fixed.zip` into the container (replace `my-ubuntu` if your container has another name):
```bash
docker cp ~/Downloads/Lab02_fixed.zip my-ubuntu:/root/
```

Inside the container:
```bash
set +H
apt update && apt install -y python3 python3-venv python3-pip jq curl unzip gnupg lsb-release wget git
# Terraform 1.10 or newer
wget -qO- https://apt.releases.hashicorp.com/gpg | gpg --dearmor -o /usr/share/keyrings/hashicorp.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" > /etc/apt/sources.list.d/hashicorp.list
apt update && apt install -y terraform
terraform version

# The repo layout the course asks for: ITMS_544/Lab02
mkdir -p ~/ITMS_544 && cd ~/ITMS_544
unzip -o ~/Lab02_fixed.zip          # creates ~/ITMS_544/Lab02
cd Lab02
export LAB=$(pwd)
chmod +x run_tests.sh scripts/*.sh
mkdir -p ScreenPrints
aws sts get-caller-identity --query Arn --output text   # must be your lab user, NOT root
```

## 1. Part A: tests (must say `180 passed`)
```bash
cd $LAB && ./run_tests.sh all
```
📸 Screenshot 1: `180 passed`

## 2. Part B: state bucket
```bash
cd $LAB/terraform/bootstrap
terraform init
terraform apply            # read the plan, type yes
terraform output -raw backend_config_command; echo
cd $LAB
```

## 3. Part G: values, init, plan, apply
```bash
cd $LAB/terraform
cp terraform.tfvars.example terraform.tfvars
MYIP=$(curl -s https://checkip.amazonaws.com)
sed -i "s#^admin_cidr .*#admin_cidr = \"$MYIP/32\"#" terraform.tfvars
sed -i 's#^alert_email .*#alert_email = "YOUR_EMAIL@hawk.illinoistech.edu"#' terraform.tfvars   # <-- put YOUR email
cat terraform.tfvars

ACCT=$(aws sts get-caller-identity --query Account --output text)
terraform init -backend-config="bucket=lab02-tfstate-$ACCT" -backend-config="region=us-east-2"
terraform fmt -recursive          # aligns the files once (otherwise fmt -check fails on 3 files)
terraform fmt -check -recursive && echo "fmt ok"
terraform validate
terraform plan -out tfplan | tee /tmp/plan.txt | tail -5     # note "Plan: N to add" for Q9
terraform apply tfplan
rm -f tfplan
terraform output
terraform state list | wc -l                                  # Q9 number
```
📸 Screenshot 2: `Apply complete! Resources: N added` and the outputs.
**Check your email now and click "Confirm subscription" from AWS SNS.**

Wait about 5 minutes for the servers to boot, then:
```bash
eval "$(terraform output -raw console_fingerprint_command)"   # run again after 2 min if empty
terraform output -raw console_url; echo
terraform output -raw admin_password; echo
```
Open the URL in your browser, click Advanced, compare the SHA-256 fingerprint and continue.
Sign in as `admin` with the password. Add the shown key to Google or Microsoft Authenticator, then enter the 6 digit code.
📸 Screenshot 3: the Dashboard after sign in.

## 4. G6: onboard the 10 employees
Onboard **james, olivia, michael** by hand on the **Onboard** page (personas: developer, developer, devops).
📸 Screenshot 4: an onboarding result page with the one-time password.

Then the rest, with the script (it asks for a fresh 6 digit code):
```bash
cd $LAB
python3 -m venv .venv && .venv/bin/pip install -q requests
URL=$(cd terraform && terraform output -raw console_url)
ADMIN_PASSWORD=$(cd terraform && terraform output -raw admin_password) .venv/bin/python scripts/seed_employees.py $URL rest
```
📸 Screenshot 5: the Dashboard with 10 active employees.

Part D role checks (expect `implicitDeny`, `allowed`, `implicitDeny`):
```bash
ACCT=$(aws sts get-caller-identity --query Account --output text)
ME=$(aws sts get-caller-identity --query Arn --output text | awk -F/ '{print $NF}')
R=arn:aws:iam::$ACCT:role/nimbus/nimbus-onboarding-svc
aws iam simulate-principal-policy --policy-source-arn $R --action-names iam:AttachUserPolicy --resource-arns arn:aws:iam::$ACCT:user/nimbus/james --context-entries ContextKeyName=iam:PolicyARN,ContextKeyValues=arn:aws:iam::aws:policy/AdministratorAccess,ContextKeyType=string --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output text
aws iam simulate-principal-policy --policy-source-arn $R --action-names iam:AttachUserPolicy --resource-arns arn:aws:iam::$ACCT:user/nimbus/james --context-entries ContextKeyName=iam:PolicyARN,ContextKeyValues=arn:aws:iam::$ACCT:policy/nimbus/Nimbus-RequireMFA,ContextKeyType=string --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output text
aws iam simulate-principal-policy --policy-source-arn $R --action-names iam:CreateLoginProfile --resource-arns arn:aws:iam::$ACCT:user/$ME --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output text
```
📸 Screenshot 6: the three results.

## 5. G7: drift
```bash
cd $LAB/terraform
SG=$(aws ec2 describe-security-groups --filters Name=group-name,Values=lab02-web --query 'SecurityGroups[0].GroupId' --output text)
RULE=$(aws ec2 describe-security-group-rules --filters Name=group-id,Values=$SG --query 'SecurityGroupRules[?!IsEgress && FromPort==`8443`].SecurityGroupRuleId' --output text)
aws ec2 modify-security-group-rules --group-id $SG --security-group-rules "SecurityGroupRuleId=$RULE,SecurityGroupRule={IpProtocol=tcp,FromPort=8443,ToPort=8443,CidrIpv4=0.0.0.0/0}"
terraform plan          # shows ~ cidr_ipv4 "0.0.0.0/0" -> "your.ip/32"
terraform apply         # type yes
```
📸 Screenshot 7: the drift plan.

## 6. Part H: experiments
H1 (from the container). **The lockout loop (step 4) blocks sign in for 5 minutes, so run it last.**
```bash
cd $LAB/terraform
URL=$(terraform output -raw console_url); IP=${URL#https://}; IP=${IP%:8443}
curl -sk -o /dev/null -w "https: %{http_code}\n" $URL/login
curl -s --max-time 5 http://$IP:8443/login; echo "plain http exit code: $?"
curl -skI $URL/login | grep -i -E 'strict-transport|x-frame|content-security|x-content-type|cache-control|referrer'
for P in 22 5001 8080; do timeout 5 bash -c "</dev/tcp/$IP/$P" && echo "port $P OPEN" || echo "port $P closed"; done
aws ec2 describe-instances --filters Name=tag:Name,Values='lab02-*' Name=instance-state-name,Values=running --query 'Reservations[].Instances[].[Tags[?Key==`Name`]|[0].Value,PrivateIpAddress,PublicIpAddress,SubnetId]' --output table
B=lab02-nimbus-$(aws sts get-caller-identity --query Account --output text)
aws s3api get-public-access-block --bucket $B --query PublicAccessBlockConfiguration
aws s3api get-bucket-encryption --bucket $B --query 'ServerSideEncryptionConfiguration.Rules[0].ApplyServerSideEncryptionByDefault'
aws s3api get-bucket-versioning --bucket $B
```

H2 (Session Manager shell on the web server):
```bash
curl -s "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb" -o /tmp/ssm.deb && dpkg -i /tmp/ssm.deb
cd $LAB/terraform
WEB=$(terraform output -json instance_ids | jq -r .web)
aws ssm start-session --target $WEB
```
Inside the session, paste:
```bash
sudo -i
export AWS_DEFAULT_REGION=us-east-2
T=/etc/nimbus/tls; D=https://10.20.11.11:5003/api/employees
curl -s -o /dev/null -w "1 no client certificate: %{http_code}\n" --cacert $T/ca.pem $D
curl -s -o /dev/null -w "2 certificate, no token: %{http_code}\n" --cacert $T/ca.pem --cert $T/service.pem --key $T/service.key $D
TOKEN=$(aws ssm get-parameter --name /nimbus/internal-token/current --with-decryption --query Parameter.Value --output text)
curl -s -o /dev/null -w "3 certificate and token, no JWT: %{http_code}\n" --cacert $T/ca.pem --cert $T/service.pem --key $T/service.key -H "X-Internal-Token: $TOKEN" $D
aws iam list-users 2>&1 | tail -1
aws s3 ls 2>&1 | tail -1
curl -s -o /dev/null -w "metadata without token: %{http_code}\n" http://169.254.169.254/latest/meta-data/iam/security-credentials/
exit
exit
```
📸 Screenshot 8: `000`, `401`, `401`, two AccessDenied lines, `401`.

H3 (decode and forge the JWT). Have your authenticator open:
```bash
cd $LAB/terraform
CID=$(terraform output -raw cognito_client_id); POOL=$(terraform output -raw cognito_user_pool_id); PW=$(terraform output -raw admin_password)
SESSION=$(aws cognito-idp initiate-auth --auth-flow USER_PASSWORD_AUTH --client-id $CID --auth-parameters USERNAME=admin,PASSWORD="$PW" --query Session --output text)
read -p "6 digit code: " CODE
export TOKEN=$(aws cognito-idp respond-to-auth-challenge --client-id $CID --challenge-name SOFTWARE_TOKEN_MFA --session "$SESSION" --challenge-responses USERNAME=admin,SOFTWARE_TOKEN_MFA_CODE=$CODE --query AuthenticationResult.AccessToken --output text)
export ISS=https://cognito-idp.us-east-2.amazonaws.com/$POOL
cd $LAB && .venv/bin/pip install -q PyJWT cryptography
.venv/bin/python - <<'PY'
import base64, json, os, jwt
tok = os.environ["TOKEN"]; head, payload, sig = tok.split(".")
def b(x): return json.loads(base64.urlsafe_b64decode(x + "=" * (-len(x) % 4)))
print("HEADER ", b(head))
print("PAYLOAD", {k: v for k, v in b(payload).items() if k in ("iss","client_id","token_use","username","cognito:groups","exp")})
key = jwt.PyJWKClient(os.environ["ISS"] + "/.well-known/jwks.json").get_signing_key_from_jwt(tok).key
print("genuine token verifies for:", jwt.decode(tok, key, algorithms=["RS256"], issuer=os.environ["ISS"])["username"])
claims = b(payload); claims["username"] = "mallory"; claims["cognito:groups"] = ["admins"]
forged = head + "." + base64.urlsafe_b64encode(json.dumps(claims).encode()).rstrip(b"=").decode() + "." + sig
try: jwt.decode(forged, key, algorithms=["RS256"], issuer=os.environ["ISS"])
except jwt.PyJWTError as e: print("forged token refused:", type(e).__name__)
PY
```
📸 Screenshot 9: HEADER and PAYLOAD output and `forged token refused: InvalidSignatureError`.

Now the lockout test (H1 step 4), then the evidence (H4) about 10 minutes after the port probes:
```bash
cd $LAB/terraform; URL=$(terraform output -raw console_url)
for i in 1 2 3 4 5 6; do curl -sk -o /dev/null -w "%{http_code} " -d "username=nobody&password=wrong" $URL/login; done; echo
aws logs filter-log-events --log-group-name /lab02/flow --max-items 10 --query 'events[].message' --output text
aws logs filter-log-events --log-group-name /lab02/app --filter-pattern '"login_failed"' --max-items 5 --query 'events[].message' --output text
```
📸 Screenshot 10: `200 200 200 200 200 429`, flow log REJECT lines and `login_failed` JSON (this works because of bug fix #4).

## 7. Part I: rotation and incident drill
```bash
cd $LAB && ./scripts/rotate_token.sh      # reload the Dashboard: it keeps working
```
Offboard **james** in the console (Offboard page). Then:
```bash
aws iam create-access-key --user-name james          # note the AccessKeyId
./scripts/investigate.sh james                       # wait a few minutes for the alert email
aws iam delete-access-key --user-name james --access-key-id AKIA_REPLACE_ME
```
📸 Screenshots 11 and 12: the offboard result, the alert email and the investigate output.

## 8. Put the screenshots in the repo and push to GitHub
Copy your screenshots from your laptop into the container:
```bash
# On your laptop (not in the container):
docker cp ~/Desktop/lab02-shots/. my-ubuntu:/root/ITMS_544/Lab02/ScreenPrints/
```
In the container (replace YOUR_GITHUB_USER). If the repo already exists from Lab01, skip `gh repo create` and just `git push`:
```bash
cd ~/ITMS_544
git config --global user.name  "Your Name"
git config --global user.email "you@hawk.illinoistech.edu"
git init 2>/dev/null; git branch -M main
git add Lab02
git status --short | grep -E 'tfstate|tfvars|tfplan|\.pem|\.key' && echo "STOP: secret file staged" || echo "clean"
git commit -m "Lab02: Terraform identity lab, fixed bugs, screenshots, LabSubmission.md"

# Option A: GitHub CLI
type gh >/dev/null 2>&1 || apt install -y gh
gh auth login                                   # choose GitHub.com, HTTPS, browser or token
gh repo create ITMS_544 --private --source=. --remote=origin --push 2>/dev/null || git push -u origin main
gh api -X PUT repos/YOUR_GITHUB_USER/ITMS_544/collaborators/vsanil1AP -f permission=push

# Option B: no gh. Create the private repo ITMS_544 on github.com, add collaborator vsanil1AP
# under Settings > Collaborators, then:
# git remote add origin https://github.com/YOUR_GITHUB_USER/ITMS_544.git && git push -u origin main
```
Submit: `https://github.com/YOUR_GITHUB_USER/ITMS_544` (the answers are in `Lab02/LabSubmission.md`).

Before you push, fill in your real numbers in `LabSubmission.md` (the `[bracketed]` values in Q9 and Q10):
```bash
nano ~/ITMS_544/Lab02/LabSubmission.md
```

## 9. Part J: clean up (do this the same day)
```bash
cd $LAB/terraform && terraform destroy          # type yes; if groups fail: ../scripts/cleanup_app_users.sh && terraform destroy
cd bootstrap && terraform destroy && cd $LAB
for R in us-east-2 us-east-1; do aws resourcegroupstaggingapi get-resources --region $R --tag-filters Key=Project,Values=lab02 --query 'ResourceTagMappingList[].ResourceARN' --output text; done
aws iam list-users --path-prefix /nimbus/ --query 'Users[].UserName' --output text
aws ec2 describe-instances --filters Name=instance-state-name,Values=running,pending --query 'Reservations[].Instances[].[InstanceId,Tags[?Key==`Name`]|[0].Value]' --output text
```
All three must print nothing.

### Troubleshooting quick hits
- `MalformedPolicyDocument` means you are still using the original policy files. Use the fixed zip.
- Dashboard says "service unavailable": wait 5 minutes (the NAT and pip install are still running).
- `Invalid credentials` on every attempt: you are locked out for 5 minutes, or your phone clock is off.
- `EntityAlreadyExists` on TechTeam and the other groups: Lab01 is not cleaned up yet. Run the Lab01 cleanup first.
