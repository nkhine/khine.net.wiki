# AWS Architecture Platform Designs

## CodeBuild Workflow
Centralise CodeBuild events and expose an API endpoint for current deployed versions.

![CodeBuild Workflow](./images/base-BaseBuildsWorkflow.drawio.png "CodeBuild Workflow")

## Multiple Origins CloudFront
CloudFront routing allows bringing all the pieces of architecture under one entry point. This simplifies client-side and brings benefits in terms of speed, caching, and price. 

![Multiple Origins CloudFront](./images/base-BaseMultipleOriginsCloudFront.drawio.png "Multiple Origins CloudFront")

## CloudFront Customer Reporing with AWS QuickSight
Using row-level security (RLS) with tag-based rules to restrict access to a dataset when embedding dashboards for anonymous users.

![CloudFront Customer Reporting](./images/base-BaseCloudFrontCustomerReporting.drawio.png "CloudFront Customer Reporting")

## Partner SftpS3 Workflow
This workflow is designed to uphold GDPR compliance by safeguarding data within the UK region before transferring it to the EU region, contingent upon the acceptance of terms.

![Partner SftpS3 Workflow](./images/base-BasePartnerSftpS3Workflow.drawio.png "Partner SftpS3 Workflow")

## Global EventBus CrossAccount Pattern

See [Global EventBus CrossAccount Pattern][1] for the source code


![Global EventBus CrossAccount Pattern](./images/base-BaseGlobalEventBusCrossAccountPattern.drawio.png "Global EventBus CrossAccount Pattern")


[1]: https://github.com/nkhine/centralised-bus