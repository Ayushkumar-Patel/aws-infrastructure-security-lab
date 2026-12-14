# CloudWatch logging and alert setup

## Agent install (Debian)

```bash
sudo apt install -y rsyslog                      # creates /var/log/auth.log and /var/log/syslog
wget https://amazoncloudwatch-agent.s3.amazonaws.com/debian/amd64/latest/amazon-cloudwatch-agent.deb
sudo dpkg -i amazon-cloudwatch-agent.deb
sudo usermod -aG adm,systemd-journal cwagent     # lets the non-root agent read system logs

sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json
sudo systemctl enable amazon-cloudwatch-agent
```

The agent config is in `cloudwatch-agent-config.json`.

## Metric filter

| Setting | Value |
|---|---|
| Log group | `ec2-ssh-auth` |
| Filter name | `SSHFailedLogins` |
| Namespace / metric | `Security` / `SSHFailedLogins` |
| Metric value / default | 1 / 0 |

Filter pattern:

```
?"Invalid user" ?"Failed password" ?"Connection closed by authenticating user" ?"authentication failure"
```

## Alarm

| Setting | Value |
|---|---|
| Alarm name | `Unauthorized-access` |
| Condition | `SSHFailedLogins` > 3 for 1 datapoint within 5 minutes |
| Statistic | Sum |
| Action | Email through an SNS topic |
