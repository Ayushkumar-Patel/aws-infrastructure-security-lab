# AWS Infrastructure Security Lab

Hardening and auditing a Debian EC2 instance on AWS using SSH hardening, Security Groups, least-privilege IAM, CloudWatch monitoring, Amazon Inspector, Lynis and a CIS benchmark scan.

## Tools

EC2 · PuTTY · Security Groups · IAM · CloudWatch · SNS · Systems Manager · Amazon Inspector · Lynis · CIS Benchmark

## Lab environment

| Item | Value |
|---|---|
| OS | Debian 13 (x86_64) |
| Instance type | t3.micro |
| Region | us-east-2 (Ohio) |
| Access | PuTTY with an RSA private key (.ppk), user `admin` |

## What I did

1. **Launched a Debian EC2 instance** with a new RSA key pair and connected to it with PuTTY.
2. **Hardened SSH:** disabled root login and password authentication, so only the private key works.
3. **Restricted the Security Group:** changed the SSH rule from `0.0.0.0/0` (anyone) to my IP only.
4. **Created a least-privilege IAM role:** the instance can only write logs to `ec2-*` log groups and send metrics, plus the AWS-managed SSM and Inspector CIS policies.
5. **Set up CloudWatch monitoring:** the CloudWatch agent sends `auth.log` and `syslog` to CloudWatch, a metric filter counts failed SSH logins, and an alarm emails me through SNS on repeated failures.
6. **Scanned and patched:** installed the SSM agent, scanned with Amazon Inspector, then upgraded the system and removed old kernels.
7. **Audited the server:** ran Lynis and an Inspector CIS Level 1 scan.

## Results

| Check | Before | After |
|---|---|---|
| SSH access | Open to the internet | My IP only |
| Root / password login | Default settings | Disabled (key only) |
| Inspector findings (Critical/High/Medium) | 4,607 | 98 |
| Failed-login alert | None | Email alert via SNS |
| Lynis hardening index | — | 65 / 100 |

## Screenshots

| Security Group after | CloudWatch alarm |
|---|---|
| ![](screenshots/05-security-group-after.png) | ![](screenshots/08-cloudwatch-alarm.png) |

| Inspector before patching | Inspector after patching |
|---|---|
| ![](screenshots/09-inspector-before.png) | ![](screenshots/10-inspector-after.png) |

All screenshots are in [`screenshots/`](screenshots/).

## Repo contents

| Folder | Contents |
|---|---|
| `configs/` | SSH hardening settings, IAM policies, CloudWatch agent config, metric filter and alarm settings |
| `screenshots/` | Evidence for each step |
| `report/` | Full lab report (PDF) |

## Key learnings

- IAM policies can be built from `AccessDenied` errors, adding only the actions that are actually needed.
- Running the CloudWatch agent as a non-root user needs group access (`adm`, `systemd-journal`) to read system logs.
- Most vulnerabilities came from the kernel; one upgrade, reboot and old-kernel cleanup removed most of them.
- Inspector CIS scans did not run on Debian 13, so Lynis was used for OS-level checks.

## References

- [Launch an EC2 instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html#ec2-launch-instance)
- [Connect to a Linux instance from Windows using PuTTY](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-from-windows.html)
- [Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html)
- [Create a least-privilege IAM role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_role-manager_least-privilege.html)
- [IAM roles for the CloudWatch agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/create-iam-roles-for-cloudwatch-agent.html)
- [Create a metric filter for a log group](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CreateMetricFilterProcedure.html)
- [Alarming on logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Alarm-On-Logs.html)
- [Install SSM Agent on Debian Server](https://docs.aws.amazon.com/systems-manager/latest/userguide/agent-install-deb.html)
- [Scanning EC2 instances with Amazon Inspector](https://docs.aws.amazon.com/inspector/latest/user/scanning-ec2.html)
- [Amazon Inspector CIS scans](https://docs.aws.amazon.com/inspector/latest/user/scanning-cis.html)

> Sensitive values (AWS account ID, IP addresses, email) are redacted in this repo.
