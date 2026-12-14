# IAM role: ayushkumar_ncpl

Trusted entity: EC2 (see `iam-trust-policy.json`).

| Policy | Type | Purpose |
|---|---|---|
| `Policy_cloudwatch` | Customer inline | CloudWatch agent writes logs to `ec2-*` log groups and sends metrics (see `iam-policy-cloudwatch.json`) |
| `AmazonSSMManagedInstanceCore` | AWS managed | Registers the instance with Systems Manager so Inspector can scan it |
| `AmazonInspector2ManagedCisPolicy` | AWS managed | Required for Inspector CIS scans |

## Least-privilege notes

- Log permissions are limited to log groups named `ec2-*` in one account and region.
- `cloudwatch:PutMetricData` and `ec2:DescribeTags` do not support resource-level restrictions, so they use `*`.
- The role has no `ssm:PutParameter`; the CloudWatch agent config is stored as a local file instead of in Parameter Store.
