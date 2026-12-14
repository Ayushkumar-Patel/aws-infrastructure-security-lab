# AWS Infrastructure Security Lab

Hardening and auditing a Debian EC2 instance on AWS using SSH hardening, Security Groups, least-privilege IAM, CloudWatch monitoring, Amazon Inspector, Lynis and a CIS benchmark scan.

## Tools
EC2 · PuTTY · Security Groups · IAM · CloudWatch · SNS · Systems Manager · Amazon Inspector · Lynis · CIS Benchmark

## What I did
1. Launched a Debian EC2 instance and connected with PuTTY using a private key
2. Hardened SSH: disabled root login and password authentication
3. Restricted the Security Group so SSH is allowed only from my IP
4. Created a least-privilege IAM role for the CloudWatch agent, SSM and Inspector
5. Sent SSH logs to CloudWatch and created an alarm that emails on repeated failed logins
6. Scanned with Amazon Inspector, then patched the server
7. Audited the server with Lynis and an Inspector CIS scan

## Results
| Check | Before | After |
|---|---|---|
| SSH access | Open to internet | My IP only |
| Root / password login | Default | Disabled |
| Inspector findings (C/H/M) | 4,607 | 98 |
| Failed-login alert | None | Email alert |

## Screenshots
| Security Group after | CloudWatch alarm |
|---|---|
| ![](screenshots/05-security-group-after.png) | ![](screenshots/08-cloudwatch-alarm.png) |

| Inspector before | Inspector after |
|---|---|
| ![](screenshots/09-inspector-before.png) | ![](screenshots/10-inspector-after.png) |

## Repo contents
- `report/`: full lab report (PDF)
- `configs/`: SSH hardening, IAM policies, CloudWatch agent config, metric filter
- `screenshots/`: evidence for each step

## Key learnings
- Building IAM policies from AccessDenied errors, granting only what's needed
- Inspector CIS scans don't yet support Debian 13; Lynis covered OS-level checks
- Most vulnerabilities came from the kernel; one patch-and-reboot removed most of them
