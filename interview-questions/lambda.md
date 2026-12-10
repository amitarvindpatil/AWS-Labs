#### Lambda
- lambda is serverless comupte service that execute on specific Event
where you deploy code and execute against specific events such as api-gateways,s3 etc

- lambda supports runtimes like python,java,c#,nodejs.

- Monitoring with cloudwatch
- Use IAM Role and policies for permissions
- timeout - 30 min max 
- Pay per usage

-integrated with

    - dynamodb
    - s3
    - rds
    - api-gateways
    - sqs
    - sns
    - cloudwatch
    - Eventbridge
    - step-functions
    - secrets manager
    - IAM 


#### How would you design a production-ready serverless REST API?
- API gateways for declare Rest-api's
- AWS lambda function service for deploy business logic
- DynamoDB and RDS for data storages 
- cloudwatch for monitoring the production
- IAM ROles and permissions provide least privileges
- Terraform for configure infrastructure
- Github Action for CICD 

Importent consideration
- Authentication and authrization
- Rate limitation
- Cost Optimization
- Deployment rollback 
- Monitoring alarms

#### What is Cold Start and Warm Start?
- Cold start is  when lambda initialize with new execution environment before runing function

- warm start is when lambda reuses the existing initialize execution environment

#### Explain Lambda Concurrency?

- Number of lambda invocation execute simulteniously
- Concurrency = request per second * average execute duration

#### How do you handle asynchronous processing in Lambda?
- For asynchronous workloads, i prefer AWS SQS for decoupling Services 

- e.g.
- application sends messages to SQS. Lambda polls the queue,processing the message and store in dynamodb

#### What happens if Lambda execution fails?

- i configure approprite retries , use dead letter queue or failure destination where supported, alarms.

#### Your Lambda function is running slowly. How do you troubleshoot it?
- Check cloudwatch matrics and logs
- Duration, memory size,code Error's,Database query duration,  etc.
- VPC networking, Timeouts etc
- improving the mem of CPU, code optimization, Reduce unnessary API's 

#### How do you secure AWS Lambda functions?

- least privileges IAM execution roles 
- Resource-based permissions
- cross account access control
- Secrets Managers for parameter stores
- Encryption with AWS KMS
- use private subnets if it required
- security group restriction
- VPC endpoints for supported service

#### How can Lambda access resources inside a private VPC?
- lambda can connect resouces in VPC by configuration VPC SubnetIDs and Security group
- use approprite private subnets
- configuration security groups
- Use NAT or suitable VPC Endpoints when outbond access needed

#### How do you deploy Lambda using Terraform?
- IAM Execution Role and Policies
- Lambda Fucntion
- Runtimes declaration
- Python Code and dependancies
- Event trigger

#### Your Lambda deployment package exceeds AWS size limits. What would you do?
- remove unnessary dependancies
- use smaller dependancies package
- Seprete reusable dependancies into lambda layers
- Exclude testfile and cache
- move large assets to s3 

#### Your Lambda function works locally but fails in AWS. How would you troubleshoot
Compare
- python version or runtimes
- Enviromental variables
- IAM permissions
- Dependancies 
- Timeouts and memory settings
- File System path

#### How would you migrate hundreds of Lambda functions to a newer Python runtime?
