Welcome to the aws-cdk-lambda-appsync-s3-dynamodb wiki!
Ref:https://towardsthecloud.com/install-aws-cdk


**Step 1** - Install CDK on Mac
 
`npm install -g aws-cdk`

**Step 2**- Check whether the CDK installed

`cdk --version`

<img width="351" alt="Screenshot 2023-06-22 at 16 01 54" src="https://github.com/serkansakinmaz/aws-cdk-lambda-s3-opensearch/assets/9808391/3a146259-53a7-4fcf-97e7-2373faa1b54e">

**Step 2**- Create a directory 
`mkdir lambda-s3-dynamodb`

**Step 3**- Create the sample project

`cdk init sample-app --language python`

<img width="548" alt="Screenshot 2023-06-22 at 16 15 29" src="https://github.com/serkansakinmaz/aws-cdk-lambda-s3-opensearch/assets/9808391/0dd35742-e748-4f24-95a2-c5c6462cf38e">

The structure of the project

<img width="442" alt="Screenshot 2023-06-22 at 16 16 35" src="https://github.com/serkansakinmaz/aws-cdk-lambda-s3-opensearch/assets/9808391/fa57fba3-3174-4648-9daa-1de2a01389ca">

**Step 4**- Build the application via following command

`cdk synth`

**Step 5**- Deploy the application via following command

`cdk deploy`

# DynamoDB creation 
We are going to add a table do DynamoDB to make RUD operations from AppSync

Step 1 - Create a DynamoDB table

        table = dynamodb.Table(
            self,
            table_name,
            table_name=table_name,
            partition_key={'name': 'ID', 'type': AttributeType.STRING},
            billing_mode=BillingMode.PAY_PER_REQUEST)

<img width="615" alt="Screenshot 2023-06-28 at 16 52 14" src="https://github.com/serkansakinmaz/aws-cdk-dynamodb/assets/9808391/9f86f15a-266b-49af-8873-5044a4714853">


