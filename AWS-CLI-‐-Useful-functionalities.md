# AWS CLI

- [AWS CLI](#aws-cli)
  - [Installation](#installation)
  - [Configure account](#configure-account)
    - [Configuration file](#configuration-file)
  - [Api Gateway](#api-gateway)
    - [Api List](#api-list)
    - [Api Filter List](#api-filter-list)
    - [Api Stages](#api-stages)
    - [API Endpoint construction](#api-endpoint-construction)
  - [Lambda](#lambda)
  - [DynamoDB](#dynamodb)
    - [list-tables](#list-tables)
    - [Table scan](#table-scan)
    - [Table Get number of items](#table-get-number-of-items)
    - [Create Table](#create-table)
    - [Describe Table](#describe-table)
    - [Get an Item](#get-an-item)
    - [Return all questions for a given quiz, by looking for its value](#return-all-questions-for-a-given-quiz-by-looking-for-its-value)
    - [Bulk insert](#bulk-insert)
  - [S3 Bucket](#s3-bucket)
    - [Set the website configuration for a bucket](#set-the-website-configuration-for-a-bucket)
    - [Copies a local file or S3 object to another location locally or in S3](#copies-a-local-file-or-s3-object-to-another-location-locally-or-in-s3)
  - [Misc](#misc)
    - [get-user](#get-user)
    - [AWS Account number](#aws-account-number)
    - [AWS Account Summary](#aws-account-summary)


## Installation
https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

Verify that the AWS CLI installed correctly.
```console
$ aws --version
aws-cli/2.15.25 Python/3.11.8 Linux/5.15.0-122-generic exe/x86_64.ubuntu.22 prompt/off
```

## Configure account

```console
$ aws configure
AWS Access Key ID [None]: ****************PJ5W
AWS Secret Access Key [None]: ****************pgkv
Default region name [None]: eu-north-1
Default output format [None]: json
```

### Configuration file
The credentials and config file are updated when you run the command aws configure. The config file is located at `~/.aws/config` on Linux or macOS, or at `C:\Users\USERNAME\.aws\config` on Windows.


## Api Gateway

### Api List

Querying uses [JMESPath syntax](https://jmespath.org/) to create expressions for filtering your output. To learn JMESPath syntax, see [Tutorial](https://jmespath.org/tutorial.html) on the JMESPath website.

```console
$ aws apigateway get-rest-apis --query items[*].[name,id]
[
    [
        "team-b-groupfunction-API",
        "23e9ng82e8"
    ],
    [
        "sam-app",
        "6rto5kpz03"
    ],
    [
        "MYAPI",
        "8f825kho71"
    ],
    [
        "testdb1",
        "9fmvepdp5i"
    ],
    [
        "Quiz_BS",
        "dfb9kzyg21"
    ],
    [
        "elmiraAPI-recepises",
        "f5hc717xaa"
    ],
]
```


### Api Filter List
```console
$ aws apigateway get-rest-apis --query 'items[?contains(name, `BS`) == `true`]'
[
    {
        "id": "dfb9kzyg21",
        "name": "Quiz_BS",
        "description": "API for managing quizzes in DynamoDB.",
        "createdDate": "2024-10-01T00:41:47+02:00",
        "apiKeySource": "HEADER",
        "endpointConfiguration": {
            "types": [
                "REGIONAL"
            ]
        },
        "disableExecuteApiEndpoint": false,
        "rootResourceId": "9p52a3goh4"
    }
]
```

### Api Stages
```console
$ aws apigateway get-stages --rest-api-id dfb9kzyg21
{
    "item": [
        {
            "deploymentId": "00796w",
            "stageName": "prod",
            "cacheClusterEnabled": false,
            "cacheClusterSize": "0.5",
            "cacheClusterStatus": "NOT_AVAILABLE",
            "methodSettings": {},
            "tracingEnabled": false,
            "createdDate": "2024-10-01T00:50:06+02:00",
            "lastUpdatedDate": "2024-10-01T00:50:06+02:00"
        }
    ]
}
```

### API Endpoint construction
```
https://<restApiId>.execute-api.<region>.amazonaws.com/<stageName>
https://dfb9kzyg21.execute-api.eu-north-1.amazonaws.com/prod
```

## Lambda

```console
$ aws lambda list-functions --query 'Functions[?contains(FunctionName, `BS`) == `true`]'

[
    {
        "FunctionName": "Quiz_BS",
        "FunctionArn": "arn:aws:lambda:eu-north-1:600627324265:function:Quiz_BS",
        "Runtime": "python3.12",
        "Role": "arn:aws:iam::600627324265:role/bugsquashers-lambda-role",
        "Handler": "lambda_function.lambda_handler",
        "CodeSize": 1238,
        "Description": "",
        "Timeout": 3,
        "MemorySize": 128,
        "LastModified": "2024-10-01T10:23:02.000+0000",
        "CodeSha256": "edrZWJhejWO7dG5bjSZ8P2ntIH63brJCgJj8paamyfs=",
        "Version": "$LATEST",
        "TracingConfig": {
            "Mode": "PassThrough"
        },
        "RevisionId": "58561578-8826-4135-aebc-f0a2749461cf",
        "PackageType": "Zip",
        "Architectures": [
            "x86_64"
        ],
        "EphemeralStorage": {
            "Size": 512
        },
        "SnapStart": {
            "ApplyOn": "None",
            "OptimizationStatus": "Off"
        },
        "LoggingConfig": {
            "LogFormat": "Text",
            "LogGroup": "/aws/lambda/Quiz_BS"
        }
    }
]
```

## DynamoDB

### list-tables

```console
$ aws dynamodb list-tables
{
    "TableNames": [
        "BaseballStats-Negar",
        "Irini_quiz_table",
        "Irini_student_attempts_table",
        "Quiz",
        "QuizApp",
        "QuizBS",
        "QuizQuestions",
        "QuizTable",
        "Users",
        "VaishaliDB",
        "bertrand_test",
        "bertrand_test_scoring",
        "dynamodbtable",
        "elmira-2",
        "myrecipes",
        "new",
        "recipes",
        "recipes-table-negar",
        "teamb_QuizQuestions",
        "teamb_QuizQuestions1",
        "teamb_QuizQuestions2",
        "vaishaliQuestionTable",
        "vaishaliQuizTable",
        "yannis_questions"
    ]
}
```

### Table scan
```console
$ aws dynamodb scan --table-name bertrand_test_scoring
```

### Table Get number of items
```console
$ aws dynamodb scan --table-name bertrand_quizzes --select "COUNT"
{
    "Count": 102,
    "ScannedCount": 102,
    "ConsumedCapacity": null
}
```

### [Create Table](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_CreateTable.html)

```console
$ aws dynamodb create-table \
    --table-name bertrand_test \
    --attribute-definitions AttributeName=QuizId,AttributeType=S AttributeName=QuestionId,AttributeType=S \
    --key-schema AttributeName=QuizId,KeyType=HASH AttributeName=QuestionId,KeyType=RANGE \
    --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5 \
    --tags Key=Owner,Value=Team-a
```
### [Describe Table](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_DescribeTable.html)

```console
$ aws dynamodb describe-table --table-name bertrand_quizzes
{
    "Table": {
        "AttributeDefinitions": [
            {
                "AttributeName": "uuid",
                "AttributeType": "S"
            }
        ],
        "TableName": "bertrand_quizzes",
        "KeySchema": [
            {
                "AttributeName": "uuid",
                "KeyType": "HASH"
            }
        ],
        "TableStatus": "ACTIVE",
        "CreationDateTime": "2024-09-16T11:06:34.195000+02:00",
        "ProvisionedThroughput": {
            "NumberOfDecreasesToday": 0,
            "ReadCapacityUnits": 5,
            "WriteCapacityUnits": 5
        },
        "TableSizeBytes": 52094,
        "ItemCount": 102,
        "TableArn": "arn:aws:dynamodb:eu-north-1:600627324265:table/bertrand_quizzes",
        "TableId": "f51572c1-7047-45db-94fe-55b269afa03f",
        "TableClassSummary": {
            "TableClass": "STANDARD"
        },
        "DeletionProtectionEnabled": false
    }
}
```

### [Get an Item](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_GetItem.html)

``` console
$ aws dynamodb get-item \
    --table-name bertrand_test \
    --key '{"QuizId": {"S": "550e8400-e29b-41d4-a716-446655440000"},"QuestionId": {"S": "550e8400-e29b-41d4-a716-446655440001"}}'
```


### Return all questions for a given quiz, by looking for its value

```console
$ aws dynamodb scan \
    --table-name bertrand_test \
    --filter-expression "quiz = :q1" \
    --expression-attribute-values "{ \":q1\" : { \"S\" : \"History of Microsoft\" } }"
```

### [Bulk insert](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/dynamodb/batch-write-item.html)
``` console
$ aws dynamodb batch-write-item --request-items file://batch.json
```
### Delete Table
``` console
$ aws dynamodb delete-table --table-name my-table
{
    "TableDescription": {
        "TableName": "my-table",
        "TableStatus": "DELETING",
        "ProvisionedThroughput": {
            "NumberOfDecreasesToday": 0,
            "ReadCapacityUnits": 5,
            "WriteCapacityUnits": 5
        },
        "TableSizeBytes": 0,
        "ItemCount": 0,
        "TableArn": "arn:aws:dynamodb:eu-north-1:600627324265:table/my-table",
        "TableId": "3cd6b8a7-7ecd-4e45-9766-799cc3a93dc1",
        "DeletionProtectionEnabled": false
    }
}
```

## S3 Bucket

### Set the website configuration for a bucket
aws s3 website s3://bertrand-quizzes --index-document index.html

### Copies a local file or S3 object to another location locally or in S3
aws s3 cp index.html s3://bertrand-quizzes

## Misc

### get-user
```console
$ aws iam get-user
```
```json
{
    "User": {
        "Path": "/",
        "UserName": "team-a",
        "UserId": "*******************KYB",
        "Arn": "arn:aws:iam::600627324265:user/team-a",
        "CreateDate": "2024-08-27T12:12:36+00:00",
        "PasswordLastUsed": "2024-09-17T07:43:51+00:00",
        "Tags": [
            {
                "Key": "*******************J5W",
                "Value": "team-a-access-key"
            }
        ]
    }
}
```

### AWS Account number
```console
$ aws sts get-caller-identity
{
    "UserId": "*******************KYB",
    "Account": "600627324265",
    "Arn": "arn:aws:iam::600627324265:user/team-a"
}
```

### AWS Account Summary
```console
$ aws iam get-account-summary
{
    "SummaryMap": {
        "GroupPolicySizeQuota": 5120,
        "InstanceProfilesQuota": 1000,
        "Policies": 72,
        "GroupsPerUserQuota": 10,
        "InstanceProfiles": 0,
        "AttachedPoliciesPerUserQuota": 10,
        "Users": 2,
        "PoliciesQuota": 1500,
        "Providers": 0,
        "AccountMFAEnabled": 0,
        "AccessKeysPerUserQuota": 2,
        "AssumeRolePolicySizeQuota": 2048,
        "PolicyVersionsInUseQuota": 10000,
        "GlobalEndpointTokenVersion": 1,
        "VersionsPerPolicyQuota": 5,
        "AttachedPoliciesPerGroupQuota": 10,
        "PolicySizeQuota": 6144,
        "Groups": 0,
        "AccountSigningCertificatesPresent": 0,
        "UsersQuota": 5000,
        "ServerCertificatesQuota": 20,
        "MFADevices": 0,
        "UserPolicySizeQuota": 2048,
        "PolicyVersionsInUse": 81,
        "ServerCertificates": 0,
        "Roles": 65,
        "RolesQuota": 1000,
        "SigningCertificatesPerUserQuota": 2,
        "MFADevicesInUse": 0,
        "RolePolicySizeQuota": 10240,
        "AttachedPoliciesPerRoleQuota": 10,
        "AccountAccessKeysPresent": 0,
        "AccountPasswordPresent": 1,
        "GroupsQuota": 300
    }
}
```