
## Event Bridge

Amazon Event bridge is Serverless,event-driven service that connect AWS services, application and SaaS platform using events

#### 1. How AWS Event bridge works 
- application aws where uploading files to s3 should trigger a lambda function
architecture
- A file uploaded to AWS s3
- S3 send an event to event-bridge (When event-bridge notification enable)
- EventBridge  evaluates the event against configured rules
- matching rule routes the event to AWS lambda
- lambda function process the file

EventBridge also routes to SQS,SNS,Step Function and other supported targets

#### EventBridge vs SQS vs SNS
# AWS EventBridge vs SQS vs SNS

| Feature | Amazon EventBridge | Amazon SQS | Amazon SNS |
|---|---|---|---|
| **Primary purpose** | Event routing | Message queuing | Pub/sub messaging |
| **Event filtering** | Advanced JSON event patterns | Limited | Attribute/body filtering |
| **Message storage** | Archives supported | Queue retention | Not a durable queue |
| **Multiple targets** | Yes | Usually one processing consumer per message | Yes |
| **Scheduling** | EventBridge Scheduler | No native scheduler | No native scheduler |
| **Typical use** | Event-driven microservices | Background processing | Notifications and fan-out |
#### What is the difference between EventBridge and CloudWatch Events?
EventBridge evolved from CloudWatch Events with additional capabilities such as custom event buses,SaaS integration,Schema discovery and advanced event routing

#### How does EventBridge integrate with AWS Lambda?
- EventBridge evaluates incoming events against rule.
- when event match the rules, Event invoke configured lambda function
- The lambda requied resouced-based permission allowing EventBridge to invoke it.


#### What happens when EventBridge cannot invoke Lambda?
- EventBridge Automatically retries sending event to targets if failed
- Standard EventBridge supported 24hrs event age and 185 attempts as per retry policy
- after retries are exahsted, best practice is configured dead letter queue and cloud-watch alarm 

#### Can EventBridge trigger multiple Lambda functions?
YES, A single EventBridge rule can routes a matching to multiple targets

#### How do you prevent duplicate event processing?
- We prevent duplicate event processing by Storing Unique Event ID in DynamoDB and skipping event that already processed

#### How do you secure EventBridge?
I implement
- IAM least-privilges policy
- Event Bus resouced-based policy
- Encryption using AWS KMS where applicable
- CloudWatch Monitoring

#### EventBridge vs EventBridge Scheduler: What's the difference?
| EventBridge Rules | EventBridge Scheduler |
|---|---|
| Primarily used for event routing | Dedicated scheduling service |
| Supports event pattern matching | Supports time-based schedules |
| Supports scheduled rules on the default event bus | Supports one-time and recurring schedules |
| Scheduled rules use UTC | Supports different time zones |

#### You have 100 Lambda functions running in different AWS accounts. How would you design centralized event-driven automation?
- I would use EventBridge with centralized event bus to collect events from multiple accounts
- EventBridge rule would filter and routes event to lambda,SQS or step function.
- i use terrafrom for automation, cloud-watch for monitoring and retries with DLQ.


