# SIEM

## Base accounts with Office 365 SSO
![Base accounts](./images/base-BaseAccounts.drawio.png "Base accounts")

Use [AWS Cloud Cost Intelligence Dashboard][3] to get a comprehensive cost and usage details, with resource level granularity to help you optimize cost, track your usage goals. Use the [CLI][4] to install the dashboard.

## Logging and Monitoring
Having a good logging strategy for our AWS Services is a recommended best
practice in every case. It increases operational visibility and strengthens our security posture in a measurable manner.

The **AwsLoggingStack** sets that up for seven of the AWS services where it
is most frequently needed, handling everything from bucket to query for:

- Application Load Balancer
- CloudFront
- CloudTrail
- VPC FlowLogs
- S3(Access Logs)
- SES
- WAF

![Base Centralised Logging with Wazuh Cluster](./images/base-BaseCentralisedLogging.drawio.png "Base Centralised Logging with Wazuh Cluster")

Resources:
- Wazuh: [Installation Guide][1]
- Steampipe: [Steampipe][2]

## Security
[Scan for security vulnerabilities and formatting errors][5]
[GitHub Super Linter][6]

[1]: https://documentation.wazuh.com/current/installation-guide/index.html
[2]: https://hub.steampipe.io/
[3]: https://aws.amazon.com/blogs/awsmarketplace/using-cudos-dashboard-visualizations-aws-marketplace-spend-visibility-optimization/
[4]: https://pypi.org/project/cid-cmd/
[5]: https://docs.aws.amazon.com/prescriptive-guidance/latest/best-practices-cdk-typescript-iac/security-formatting-best-practices.html
[6]: https://github.com/marketplace/actions/super-linter