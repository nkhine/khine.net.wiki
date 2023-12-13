# AWS Architecture Platform Designs

## Base accounts with Office 365 SSO
![Base accounts](./images/base-BaseAccounts.drawio.png "Base accounts")

## Base builds workflow
![Base builds workflow](./images/base-BaseBuildsWorkflow.drawio.png "Base builds workflow")

## Base Multiple Origins CloudFront
CloudFront routing allows bringing all the pieces of architecture under one entry point. This simplifies client-side and brings benefits in terms of speed, caching, and price. 

![Base Multiple Origins CloudFront](./images/base-BaseMultipleOriginsCloudFront.drawio.png "Base Multiple Origins CloudFront")

## CloudFront Customer Reporing with AWS QuickSight
Using row-level security (RLS) with tag-based rules to restrict access to a dataset when embedding dashboards for anonymous users.

![Base CloudFront Customer Reporting](./images/base-BaseCloudFrontCustomerReporting.drawio.png "Base CloudFront Customer Reporting")

## Base Partner SftpS3 Workflow
This workflow is designed to uphold GDPR compliance by safeguarding data within the UK region before transferring it to the EU region, contingent upon the acceptance of terms.

![Base Partner SftpS3 Workflow](./images/base-BasePartnerSftpS3Workflow.drawio.png "Base Partner SftpS3 Workflow")

## Base Global EventBus CrossAccount Pattern

See [Global EventBus CrossAccount Pattern][1] for the source code


![Base Global EventBus CrossAccount Pattern](./images/base-BaseGlobalEventBusCrossAccountPattern.drawio.png "Base Global EventBus CrossAccount Pattern")


[1]: https://github.com/nkhine/centralised-bus