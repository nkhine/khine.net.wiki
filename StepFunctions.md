# Workflows

## Speech to Text Transcription Workflow

Audio file gets uploaded to S3 which triggers the transcription workflow.

![Speech to Text Transcription Workflow](./images/base-BaseTranscriptionWorkflow.png "Speech to Text Transcription Workflow")
	
## Cognito Passwordless User Registration and Authentication

Worflow used in registering users in AWS Cognito Pool

![Cognito Passwordless User Registration and Authentication](./images/base-BaseCognitoPasswordlessWorkflow.png "Cognito Passwordless User Registration and Authentication")

## Restore ES Cluster in a different AWS Account

- Initiate snapshot and record snapshot metadata in DynamoDb table (this is done in es-backup)
- Once the native snapshot is complete, create a new ES cluster in the region and restore the snapshot into that
- Update the custom domain (https://aws.amazon.com/about-aws/whats-new/2020/11/amazon-elasticsearch-service-now-supports-defining-a-custom-name-for-your-domain-endpoint/) for that endpoint on Route53
- Delete old ES cluster in that region if ES cluster exists.

![Restore ES Cluster in a different AWS Account](https://user-images.githubusercontent.com/7921368/104106842-4a58fe00-52b0-11eb-87e3-37e18a40e67c.png "Restore ES Cluster in a different AWS Account")

## Architecture overview
![Architecture overview](./images/base-BaseMultiRegionDeploymentProcess.drawio.png "Architecture overview")

## DynamoDB Backup Restore Workflow

1. API Gateway post request

```terminal
curl https://qfkutwiza6.execute-api.eu-west-1.amazonaws.com/prod/dynamo -H 'X-Api-Key: ***' -d '{"prefix": "PRODUCTION_", "db_region": "eu-west-1", "regions": ["eu-west-3","eu-south-1"], "environment": "prod"}'
```
Start a step function, to:
- access the region and list all the dynamoDB tables with prefix which was set in the post request
-  for each table:
    - enable backup if it isn't enabled
    - create a backup - https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DataExport.Requesting.html and export it to S3 (https://aws.amazon.com/premiumsupport/knowledge-center/back-up-dynamodb-s3/)
    - wait for it to complete

![DynamoDB Backup Restore Architecture](./images/base-BaseDynamoDBBackupRestoreArchitecture.drawio.png "DynamoDB Backup Restore Architecture")

base-BaseDynamoDBBackupRestoreArchitecture.drawio.png
![DynamoDB Backup Restore Workflow](./images/base-BaseDynamoDBBackupRestoreWorkflow.drawio.png "DynamoDB Backup Restore Workflow")