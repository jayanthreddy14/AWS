Basic AWS Lambda Interview Questions

1. What is AWS Lambda?
AWS Lambda is a serverless compute service that lets you run code without provisioning or managing servers. Lambda runs code only when needed and scales automatically, from a few requests per day to thousands per second.

2. What are the main components of a Lambda function?
The main components of a Lambda function are:

Handler: This is the entry point for our function, a method in our code that processes the invocation event. Think of it as the "main" function of our Lambda code.
Event: This is the JSON-formatted input data that triggers the function's execution. It carries information about what initiated the function call.
Context: This is an object containing runtime information about the function's execution environment. It includes details like function name, version, memory limits, request ID, and remaining execution time.
Environment variables: These are key-value pairs that you can set to configure your Lambda function's behavior without modifying the code itself. They are often used to store API keys, database credentials, or other settings.

3. Explain cold starts vs. warm starts.
• Answer. A cold start occurs when Lambda creates a new execution environment to handle an incoming request—downloading your code, starting the runtime, and running initialization code outside the main handler. A warm start reuses an existing, frozen execution environment from a previous invocation, skipping the setup delay. Interpreted languages like Python and Node.js generally experience faster cold starts than compiled runtimes like Java or C#.


4. Why must Lambda functions be stateless?
• Answer. Because AWS dynamically spins up, reuses, and destroys execution environments based on traffic, you cannot rely on local disk state (beyond temporary caching in /tmp) or in-memory variables persisting across different invocations. Persistent state must be stored externally in services like Amazon DynamoDB, Amazon S3, or Amazon ElastiCache.

5. What languages does Lambda support?
Lambda natively supports Node.js, Python, Ruby, Java, Go, C#, and PowerShell. This means we can write our Lambda functions directly in these languages without additional setup.

Additionally, Lambda allows us to use custom runtimes, providing the flexibility to package our function code and dependencies in a container image. This enables support for virtually any programming language, allowing us to choose the tool that best suits our needs.

6. How to create a Lambda function?
There are several ways to create Lambda functions:

Method

Description

Best Suited For

Lambda Console

Write code directly in the browser's editor.

Simple functions, quick testing

Deployment Package

Package code and dependencies into a ZIP archive and upload.

Larger projects, complex functions

Container Image

Package function as a Docker container image.

Custom runtimes, specific configurations

Infrastructure-as-Code

Define functions and resources in declarative code using AWS SAM, CloudFormation, or CDK.

Managing complex serverless applications, automation

7. What are the different ways to invoke a Lambda Function?
We can invoke Lambda functions in several ways:

Synchronous invocation: The client waits for the function to complete and return a response.
Asynchronous invocation: The client doesn't wait for a response—Lambda executes the function in the background.
Event source mapping: Lambda automatically polls services like DynamoDB or Kinesis and invokes functions based on events.
Other methods: These include API Gateway, AWS SDKs, or scheduled invocations via Amazon EventBridge.


8. Compare Reserved Concurrency and Provisioned Concurrency.
• Answer.
	• Reserved Concurrency sets a hard ceiling on the maximum number of simultaneous instances a function can use (protecting downstream databases from overload) while guaranteeing that capacity is reserved from your account pool at no extra cost.
	• Provisioned Concurrency keeps a specified number of execution environments pre-initialized and warm at all times to eliminate cold start latency, incurring an ongoing hourly cos


9. How do you manage secrets and database connections securely inside Lambda?
• Answer.
	• Secrets. Store credentials in AWS Secrets Manager or AWS Systems Manager Parameter Store rather than plaintext environment variables, and cache them in memory during the initialization phase.
	• Database Connections. Initialize database clients outside the handler function to reuse connections across warm invocations. For relational databases like Amazon RDS, use Amazon RDS Proxy to pool connections and prevent Lambda spikes from exhausting database connection limits.

10. What are Lambda Layers, and when should you use them?
• Answer. A Lambda Layer is a .zip archive containing supplementary code, custom runtimes, or shared dependencies (such as SDKs or utility libraries). Layers keep your deployment package small and allow multiple functions to share common dependencies cleanly.

Intermediate AWS Lambda Interview Questions


1. How can we deploy dependencies alongside Lambda code?
There are a few options for packaging dependencies with Lambda code:

Direct inclusion: For interpreted languages, we can put dependency files along with our function code in the .zip deployment package.
Lambda layers: For compiled languages or larger dependencies, we can use Lambda layers to separately package and share common dependencies across functions.
Container images: We can also package dependencies in container images along with the Lambda function code and a custom runtime.

2. How can we optimize the performance of Lambda functions?
We have several options to optimize Lambda functions:

Memory allocation: Choosing the right memory size is crucial for balancing cost and performance. Tools like AWS Lambda Power Tuning can help find the optimal configuration.
Package size: Smaller function packages lead to faster cold starts (the time it takes for a Lambda function to initialize on its first invocation). Minimize package size by removing unnecessary dependencies and compressing code.
Lambda SnapStart: This feature pre-initializes function environments, significantly reducing cold start times for specific runtimes.
Provisioned concurrency: Configure provisioned concurrency to keep function instances warm, ensuring consistent response times for critical workloads.
Timeouts and concurrency limits: Set appropriate timeouts and reserved concurrency to prevent runaway functions and maintain a stable Lambda environment.

3. What tools can you use to monitor and debug Lambda functions?
Lambda automatically sends metrics to Amazon CloudWatch, including number of requests, latency, error rates, and more.

We can use CloudWatch Logs to access logs that our function code and the Lambda runtime generate.

For tracing and troubleshooting the performance of distributed Lambda applications, we can use AWS X-Ray.

4. What are Lambda extensions used for?
Lambda extensions enable us to enhance our functions by integrating with monitoring, observability, security, and governance tools.

Extensions can run as separate processes in the execution environment to capture diagnostic information or send data to custom destinations.

Examples include the Datadog extension for metrics and traces, and the AWS AppConfig extension for dynamic configuration updates.

5. What is an event source mapping?
An event source mapping is a Lambda resource that reads items from an event source and invokes a function.

We can use event source mappings to process items from Amazon DynamoDB streams, Amazon Kinesis streams, Amazon MQ queues, self-managed Apache Kafka, Amazon SQS queues, and more.

Lambda provides a polling mechanism to read batches of records from the event sources and invoke a function.



Advanced AWS Lambda Interview Questions


1. How do you control access to Lambda functions?
AWS Lambda uses IAM (Identity and Access Management) to control access at two levels:

Resource-based policies specify which AWS accounts, services, and resources are allowed to invoke the function.
The function's execution role determines what AWS services and resources the function code can access. Following the principle of least privilege, these policies should be as restrictive as possible while still allowing the function to perform its intended tasks.

2. How can you minimize cold starts in Lambda?
Cold starts occur when Lambda needs to initialize a new execution environment to process an invocation request. To minimize cold starts and improve our Lambda function's responsiveness, we can employ several strategies:

Utilize SnapStart: This feature (available for certain runtimes) allows us to persist initialized environments, significantly reducing startup times for subsequent invocations.
Enable provisioned concurrency: By keeping a pool of initialized environments ready, we can eliminate cold starts for predictable workloads.
Optimize package size: Reducing the size of our function package by removing unnecessary dependencies and optimizing code can accelerate the initialization process.
Language choice: Opting for languages like Go or Rust, known for faster startup times than JVM languages, can also help mitigate cold start delays.
Execution context reuse: Keeping our Lambda function code separate from the initial setup logic allows us to reuse the execution context between invocations, further reducing overhead.

3. What are some common API security best practices for Lambda?
When exposing Lambda functions via API Gateway, some security best practices include:

Using IAM or Lambda authorizers to authenticate and authorize requests.
Enabling Amazon Cognito user pools for user management.
Defining resource policies to allow or deny access based on request properties like source IPs.
Setting up mTLS for secure client-server communication.
Using AWS WAF to protect against common web exploits targeting APIs.


4. What are the differences between Lambda container images and .zip deployment packages?
Lambda container images allow packaging function code and dependencies in an OCI-compatible container format. Let’s compare container images with .zip deployment packages:

Feature

Container Images

.zip Deployment Packages

Runtime Flexibility

Bring our own runtime (any language or version)

Limited to Lambda's pre-defined runtimes

Deployment Size

Up to 10GB

Up to 250MB (unzipped)

Deployment & Cold Start

Slower deployments and potentially higher cold start latency

Faster deployments and generally lower cold start latency

Tooling & Workflow

Seamless integration with our existing container tooling and workflows

May require additional tooling for dependency management and deployment

Best Suited For

Applications with large dependencies or custom runtime requirements

Smaller applications and those compatible with Lambda's pre-defined runtimes

5. Can Lambda functions call other Lambda functions?
Yes, Lambda functions can invoke other functions directly using the AWS SDK. Common use cases include function orchestration, aggregating results from multiple functions, and fanning out event processing.

When a Lambda function invokes another, the invoked function's resource-based policy should explicitly grant access to allow invocation from the calling function.



Practical AWS Lambda Interview Questions


1. How do you implement a simple REST API using Lambda and API Gateway?
We can implement a simple REST API using Lambda and API Gateway by taking the following steps:

Create a Lambda function: Develop a Lambda function that receives input from API Gateway as an event object and returns a response object with data and status codes.
Create an API Gateway: In the API Gateway, we create a new REST API with a resource and method corresponding to the API path and the HTTP method.
Configure the integration: We configure the method's integration type as Lambda proxy and specify the function to invoke
Deploy the API: Deploy the API to generate a public URL endpoint for access.
Test thoroughly: We can use tools like cURL or Postman to ensure the API functions correctly, with the Lambda function handling requests and returning appropriate responses.


2. How do you configure a Lambda function to process events from an S3 bucket?
We can configure a Lambda function to process events from an S3 bucket by taking the steps below:

We create a Lambda function with the appropriate permissions to access the S3 bucket.
In the S3 console, we configure an event notification on the source bucket.
We choose the event types to trigger the notification, such as object creation or deletion.
We specify the Lambda function as the notification destination.
We test by performing actions on the S3 bucket that match the configured event types.
We verify that the Lambda function is invoked with an event containing details of the S3 action.


3. How do you configure a Lambda function to write data to a DynamoDB table?
We can configure a Lambda function to write data to a DynamoDB table by performing these six steps:

We create a DynamoDB table with an appropriate primary key and any required secondary indexes.
We create an IAM role for the Lambda function with permissions to access DynamoDB.
We create a Lambda function and attach the IAM role.
We use the DynamoDB SDK to create a client instance with the table name.
We use the put_item method to write items to the table, specifying the key attributes and other fields.
Test the function with sample events and use DynamoDB queries to verify data is written correctly.


4. How do you implement a scheduled Lambda function?
We can implement a scheduled Lambda function by taking these steps–we:

Create a Lambda function to perform the desired task on a schedule.
Open the Amazon EventBridge console and create a new rule.
Define a schedule expression for the rule using rate or cron syntax.
Select the Lambda function as a target for the rule.
Save the rule and test by waiting for the next scheduled event.
Verify the function's execution in CloudWatch metrics and logs.


5. How do you gradually shift traffic to a new version of a Lambda function?
To shift traffic to a new version of a Lambda function, we:

Publish a new version of the Lambda function with the updated code.
Create an alias that points to the older stable version.
Update the alias to split traffic between the old and new versions using weights (e.g., 90/10).
Gradually adjust the weights to shift more traffic to the new version while monitoring metrics.
Once satisfied, update the alias to send 100% of the traffic to the new version.
Repeat the process for the next function update, treating the previous version as the new stable version.

6. A Lambda function inside a VPC is timing out when trying to call an external API or S3. How do you fix it?
• Answer. Functions attached to a VPC do not receive public IP addresses by default. To reach the public internet, place the Lambda function in private subnets that route outbound traffic (0.0.0.0/0) through a NAT Gateway located in a public subnet. To reach AWS services like S3 or DynamoDB privately without NAT data charges, configure VPC Endpoints (Gateway or Interface endpoints).