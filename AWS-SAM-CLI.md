# AWS SAM CLI

- [AWS SAM CLI](#aws-sam-cli)
  - [Installation](#installation)
  - [Verify the installation](#verify-the-installation)
  - [Creating and deploying a stack using the CloudFormation template format.](#creating-and-deploying-a-stack-using-the-cloudformation-template-format)
    - [Directory structure](#directory-structure)
    - [src/app.py](#srcapppy)
    - [template.yaml](#templateyaml)
  - [Deploy](#deploy)
    - [samconfig.toml](#samconfigtoml)
  - [Invoke the the Lambda function with its url endpoint](#invoke-the-the-lambda-function-with-its-url-endpoint)
    - [list resources in our stack](#list-resources-in-our-stack)
    - [Get the url](#get-the-url)
    - [Invoke the the Lambda function with its url endpoint](#invoke-the-the-lambda-function-with-its-url-endpoint-1)
  - [Invoke the Lambda function locally](#invoke-the-lambda-function-locally)
  - [Start Coding!](#start-coding)



## Installation

https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html

## Verify the installation

```console
$ sam --version
SAM CLI, version 1.123.0
```

## Creating and deploying a stack using the CloudFormation template format.

### Directory structure

```console
my_sam_project/
├── src
│   └── app.py
└── template.yaml
```
### src/app.py
This is our lambda function

```python
import json

def lambda_handler(event, context):

    return {
        'statusCode': 200,
        'body': json.dumps('Hello from SAM cli!')
    }
```

### template.yaml

The goal of this file is to create a stack of the resources needed for a deployment.
It can be extremly detailled and complicated to grasp and vizualize.
I have tried to create the simplest possible working one, stripping as much options as possible.

This stack creates 1 ressource: a single lambda function with an URL endpoint.

NOTA: YAML is designed to be more human-readable and less verbose than JSON. It uses indentation rather than braces and brackets to denote nesting, which can make it easier to visualize the hierarchy of resources and parameters. YAML is often preferred for its clarity and ease of use, especially when dealing with more complex templates. However, YAML's **reliance on indentation can lead to errors if the spacing is not consistent, which requires careful attention to maintain accuracy.**

```yaml
AWSTemplateFormatVersion: '2010-09-09'  # Do not change / do not care
Transform: AWS::Serverless-2016-10-31   # Do not change / do not care
Description: Minimal SAM template # Description of your stack
Resources:
  MyFunction: # Logical ID (also called logical name) of the resource. If you change the name, the resource is deleted and replaced whem the stack is redeployed
    Type: AWS::Serverless::Function # Creates an AWS Lambda function and an AWS Identity and Access Management (IAM) execution role Resource: https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-resource-function.html
    Properties:
      CodeUri: ./src # The local path to the function. In our case .src/ (path may vary with operating systems).
      Handler: app.lambda_handler # The function within your code that is called to begin execution (via src/app.py).
      Runtime: python3.12 # language-specific environment
      FunctionUrlConfig: # HTTPS endpoint that you can use to invoke your function.
        AuthType: NONE # Access control set to NONE: open to the whole internet!
```

## Deploy


First deployment will use sam deploy --guided to set up configuration and save it as `samconfig.toml` in the current directory
```console
$ sam deploy --guided

        Stack Name [minimal-sam-function]: 
        AWS Region [eu-north-1]: 
        #Shows you resources changes to be deployed and require a 'Y' to initiate deploy
        Confirm changes before deploy [y/N]: 
        #SAM needs permission to be able to create roles to connect to the resources in your template
        Allow SAM CLI IAM role creation [Y/n]: 
        #Preserves the state of previously provisioned resources when an operation fails
        Disable rollback [y/N]:
        MyFunction Function Url has no authentication. Is this okay? [y/N]: y
        Save arguments to configuration file [Y/n]: 
        SAM configuration file [samconfig.toml]: 
        SAM configuration environment [default]: 


    Looking for resources needed for deployment:

        Managed S3 bucket: aws-sam-cli-managed-default-samclisourcebucket-f9xtctxdwxkp
        A different default S3 bucket can be set in samconfig.toml and auto resolution of buckets turned off by setting resolve_s3=False

        Saved arguments to config file
        Running 'sam deploy' for future deployments will use the parameters saved above.
        The above parameters can be changed by modifying samconfig.toml
        Learn more about samconfig.toml syntax at 
        https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-config.html

    Uploading to minimal-sam-function/3b916d4c321d3679e3da6513382ef884  235 / 235  (100.00%)

        Deploying with following values
        ===============================
        Stack name                   : minimal-sam-function
        Region                       : eu-north-1
        Confirm changeset            : False
        Disable rollback             : False
        Deployment s3 bucket         : aws-sam-cli-managed-default-samclisourcebucket-f9xtctxdwxkp
        Capabilities                 : ["CAPABILITY_IAM"]
        Parameter overrides          : {}
        Signing Profiles             : {}


Initiating deployment
=====================

        Uploading to minimal-sam-function/b3cf3d90bfc3a81b44314bc7ebd111cf.template  476 / 476  (100.00%)


Waiting for changeset to be created..

CloudFormation stack changeset
-----------------------------------------------------------------------------------
Operation       LogicalResourceId               ResourceType            Replacement
-----------------------------------------------------------------------------------
+ Add           myFunctionRole                  AWS::IAM::Role          N/A
+ Add           MyFunctionUrlPublicPermissions  AWS::Lambda::Permission N/A
+ Add           MyFunctionUrl                   AWS::Lambda::Url        N/A
+ Add           myFunction                      AWS::Lambda::Function   N/A
-----------------------------------------------------------------------------------

Changeset created successfully. arn:aws:cloudformation:eu-north-1:600627324265:changeSet/samcli-deploy1728045395/54084a25-4687-43b2-8348-1dfb0c4eca81

2024-10-04 13:23:33 - Waiting for stack create/update to complete

CloudFormation events from stack operations (refresh every 5.0 seconds)
--------------------------------------------------------------------------------------------------------------------
ResourceStatus          ResourceType                    LogicalResourceId               ResourceStatusReason      
--------------------------------------------------------------------------------------------------------------------
CREATE_IN_PROGRESS      AWS::CloudFormation::Stack      minimal-sam-function            User Initiated              
CREATE_IN_PROGRESS      AWS::IAM::Role                  myFunctionRole                  -                           
CREATE_IN_PROGRESS      AWS::IAM::Role                  myFunctionRole                  Resource creation Initiated 
CREATE_COMPLETE         AWS::IAM::Role                  myFunctionRole                  -                           
CREATE_IN_PROGRESS      AWS::Lambda::Function           myFunction                      -                           
CREATE_IN_PROGRESS      AWS::Lambda::Function           myFunction                      Resource creation Initiated 
CREATE_IN_PROGRESS      AWS::Lambda::Permission         MyFunctionUrlPublicPermissions  -  
CREATE_IN_PROGRESS      AWS::Lambda::Url                MyFunctionUrl                   -   
CREATE_IN_PROGRESS      AWS::Lambda::Url                MyFunctionUrl                   Resource creation Initiated 
CREATE_IN_PROGRESS      AWS::Lambda::Permission         MyFunctionUrlPublicPermissions  Resource creation Initiated 
CREATE_COMPLETE         AWS::Lambda::Url                MyFunctionUrl                   -  
CREATE_COMPLETE         AWS::Lambda::Permission         MyFunctionUrlPublicPermissions  - 
CREATE_COMPLETE         AWS::Lambda::Function           MyFunction                      - 
CREATE_COMPLETE         AWS::CloudFormation::Stack      minimal-sam-function            - 
------------------------------------------------------------------------------------------------------------------
Successfully created/updated stack - minimal-sam-function in eu-north-1
```

### samconfig.toml
The samconfig.toml has been created, and should have the following values
```toml
version = 0.1
[default.deploy.parameters]
stack_name = "minimal-sam-function"
resolve_s3 = true
s3_prefix = "minimal-sam-function"
region = "eu-north-1"
capabilities = "CAPABILITY_IAM"
image_repositories = []
```

## Invoke the the Lambda function with its url endpoint

### list resources in our stack

We need to first list the resources in our stack, in order to get the name (`Physical ID`) of our lambda function

```console
$ sam list resources --stack-name minimal-sam-function

---------------------------------------------------------------------------------------------------------------------------
Logical ID                      Physical ID                                                                                
---------------------------------------------------------------------------------------------------------------------------
MyFunction                      minimal-sam-function-MyFunction-JymgQB9ff0S8                                               
MyFunctionRole                  minimal-sam-function-MyFunctionRole-2CMNgJIUTJ7w                                           
MyFunctionUrl                   arn:aws:lambda:eu-north-1:600627324265:function:minimal-sam-function-MyFunction-JymgQB9ff0S8
MyFunctionUrlPublicPermissions  minimal-sam-function-MyFunctionUrlPublicPermissions-i5ak27j9SNmh                           
---------------------------------------------------------------------------------------------------------------------------

```
### Get the url

We use aws `lambda get-function-url-config` in order to get get the url from the `Physical ID` of our lambda function

```console
$ aws lambda get-function-url-config --function-name minimal-sam-function-MyFunction-JymgQB9ff0S8
{
    "FunctionUrl": "https://76ph5iyqk2fkoy6jpabivbiwzy0wfust.lambda-url.eu-north-1.on.aws/",
    "FunctionArn": "arn:aws:lambda:eu-north-1:600627324265:function:minimal-sam-function-MyFunction-JymgQB9ff0S8",
    "AuthType": "NONE",
    "CreationTime": "2024-10-04T12:37:05.214175Z",
    "LastModifiedTime": "2024-10-04T12:37:05.214175Z",
    "InvokeMode": "BUFFERED"
}
```

### Invoke the the Lambda function with its url endpoint

```console
$ curl https://76ph5iyqk2fkoy6jpabivbiwzy0wfust.lambda-url.eu-north-1.on.aws/
"Hello from SAM cli!"
```
or directly in your favorite web browser.

https://76ph5iyqk2fkoy6jpabivbiwzy0wfust.lambda-url.eu-north-1.on.aws/


## Invoke the Lambda function locally

The AWS SAM CLI builds your function in a local container using Docker. It then invokes your function and outputs your function’s response.

The first time you invoke will take some time for the building process.

```console
$ sam local invoke
Invoking app.lambda_handler (python3.12)
Local image was not found.
Removing rapid images for repo public.ecr.aws/sam/emulation-python3.12
Building image
Using local image: public.ecr.aws/lambda/python:3.12-rapid-x86_64.
Mounting /home/bertrand/Dev/aws/minimal_template/src as /var/task:ro,delegated, inside runtime container


START RequestId: 5239397a-fa92-4dc8-9e55-86e2cc6b7ffb Version: $LATEST
END RequestId: 80b4a67e-4e66-4554-aba9-fa33ec475029
REPORT RequestId: 80b4a67e-4e66-4554-aba9-fa33ec475029  Init Duration: 0.06 ms  Duration: 64.69 ms      Billed Duration: 65 ms  Memory Size: 128 MB     Max Memory Used: 128 MB
{"statusCode": 200, "body": "\"Hello from SAM cli!\""}
```

## Start Coding!

Only while developping, you can use `sam sync --stack-name minimal-sam-function --watch`, it will automatically update your local changes to your deployment!



