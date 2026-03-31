# MCP — AWS

> **What does AWS MCP give Claude?**
> Once connected, Claude can interact with your real AWS infrastructure — deploy Lambda functions, manage S3 buckets, inspect ECS/EKS containers, work with CloudFormation stacks, and follow AWS best practices — using plain English. Every action is logged in CloudTrail so nothing happens silently.

**Official repo:** https://github.com/awslabs/mcp

---

## What Claude Can Do Once Connected

| Service | Example |
|---------|---------|
| **S3** | "List all buckets, show sizes, find files older than 30 days" |
| **Lambda** | "Deploy this function, show logs, debug cold start times" |
| **ECS / EKS** | "List running containers, check health, restart a service" |
| **CloudFormation** | "Show all stacks, check drift, deploy this template" |
| **CDK** | "Generate a CDK stack for my Express API on ECS" |
| **IAM** | "What permissions does this role have? Is anything over-permissioned?" |
| **CloudWatch** | "Show errors from the last hour for my Lambda function" |
| **AWS Docs** | "What's the best way to handle S3 uploads from React Native?" |

---

## Prerequisites

Before setup, make sure you have:

1. **An AWS account** with IAM credentials
2. **AWS CLI installed and configured** on your machine
3. **Python + uvx installed** (used to run the MCP proxy)

---

## Step 1 — Install AWS CLI (if not already installed)

```bash
# Mac:
brew install awscli

# Verify:
aws --version
```

---

## Step 2 — Configure AWS credentials

```bash
aws configure
```

You will be prompted for:

```
AWS Access Key ID:     [paste your access key]
AWS Secret Access Key: [paste your secret key]
Default region name:   ap-south-1       ← use your region (e.g. Mumbai)
Default output format: json
```

**How to get your Access Key and Secret Key:**
1. Go to [console.aws.amazon.com](https://console.aws.amazon.com)
2. Click your name (top right) → **Security credentials**
3. Scroll to **Access keys** → **Create access key**
4. Copy both keys — **you won't see the secret again**

> Claude will use these credentials automatically. IAM policies control what Claude is allowed to do — it cannot exceed your own permissions.

---

## Step 3 — Install uvx (Python tool runner)

```bash
# Mac/Linux:
pip install uv

# Verify:
uvx --version
```

---

## Step 4 — Open your project in VS Code

```bash
cd your-mern-project   # or your React Native project
code .
```

---

## Step 5 — Open Claude terminal

```bash
claude
```

---

## Step 6 — Add the AWS MCP server

```bash
claude mcp add --transport stdio aws-mcp -- uvx mcp-proxy-for-aws@latest https://aws-mcp.us-east-1.api.aws/mcp
```

> This uses the official AWS MCP proxy. It reads your existing AWS credentials from `~/.aws/credentials` — no extra auth setup needed.
> You only need to run this once per machine.

---

## Step 7 — Restart Claude

```bash
exit
claude
```

---

## Step 8 — Verify the connection

Inside Claude, run:

```
/mcp
```

Find **aws-mcp** in the list. It should show **connected**.

If it shows disconnected:
- Run `aws sts get-caller-identity` in terminal to confirm your credentials work
- Make sure `uvx` is installed and in your PATH

---

## Step 9 — Start using it

You're ready. Use prompts like the ones below.

---

## Use Cases with Copy-Paste Prompts

### S3 — File storage for MERN apps

```
# List all buckets:
Use the AWS MCP to list all my S3 buckets.
Show me the region and estimated size of each one.

# Check a specific bucket:
Use the AWS MCP to list all files in my "user-uploads" bucket.
Group them by folder and tell me which ones are larger than 10MB.

# Generate pre-signed URL logic:
Use the AWS MCP to check my S3 bucket CORS settings.
Then write an Express route that generates a pre-signed URL
so React Native users can upload images directly to S3
without going through my server.
```

---

### Lambda — Serverless functions

```
# List functions:
Use the AWS MCP to list all my Lambda functions.
Show the runtime, memory, and when each was last deployed.

# Debug errors:
Use the AWS MCP to fetch the last 50 CloudWatch logs
for my "processBooking" Lambda function.
Tell me what errors are occurring and why.

# Deploy a function:
Use the AWS MCP to deploy this Node.js Lambda function.
It should trigger on S3 upload events from my "user-uploads" bucket.
[paste your function code]
```

---

### ECS — Running your Node.js API in containers

```
# Check running services:
Use the AWS MCP to list all ECS services in my cluster.
Show me which ones are healthy and which are having issues.

# Restart a service:
Use the AWS MCP to force a new deployment of my "api-service" in ECS.
Wait and tell me when it's healthy again.

# Check container logs:
Use the AWS MCP to show me the last 100 log lines
from my Express API container in ECS.
Highlight any errors or warnings.
```

---

### CloudFormation / CDK — Infrastructure as code

```
# Review existing stacks:
Use the AWS MCP to list all my CloudFormation stacks.
Tell me which ones have drifted from their template.

# Generate a CDK stack:
Use the AWS MCP to generate a CDK stack in TypeScript for:
- An ECS Fargate service running my Express + Node.js API
- A MongoDB Atlas connection via Secrets Manager
- An S3 bucket for file uploads
- CloudFront in front of S3
Follow AWS best practices.

# Check for issues:
Use the AWS MCP to review my CloudFormation template
and tell me if there are any security misconfigurations
or resources that are over-permissioned.
```

---

### IAM — Permissions and security

```
# Audit permissions:
Use the AWS MCP to list all IAM roles attached to my Lambda functions.
Tell me if any role has more permissions than it needs (least privilege check).

# Create a scoped role:
Use the AWS MCP to create an IAM role for my Express API on ECS.
It should only have permission to:
- Read/write from one specific S3 bucket
- Read secrets from Secrets Manager
- Write logs to CloudWatch
```

---

### React Native — Mobile backend on AWS

```
# Cognito auth:
Use the AWS MCP to check my Cognito User Pool configuration.
Tell me if email verification is enabled and what the password policy is.
Then help me write the React Native auth flow using Amplify.

# API Gateway:
Use the AWS MCP to list all my API Gateway endpoints.
Show me which ones have no authentication and flag them as a security risk.

# Push notifications (SNS):
Use the AWS MCP to check my SNS topics.
Help me set up a push notification flow from my Node.js backend
to React Native using SNS and Expo push tokens.
```

---

### Cost and monitoring

```
# Cost check:
Use the AWS MCP to show me my AWS cost breakdown for this month.
Tell me which services are costing the most
and suggest ways to reduce the bill for a startup MERN app.

# Performance:
Use the AWS MCP to check CloudWatch metrics for my ECS service.
Show CPU and memory usage over the last 24 hours.
Tell me if I need to scale up.
```

---

## Security Notes

- Claude **cannot exceed your IAM permissions** — if your role can't delete S3 buckets, Claude can't either
- Every action Claude takes is **logged in AWS CloudTrail** — full audit trail
- Credentials are read from `~/.aws/credentials` — never passed as plain text
- Use **least-privilege IAM roles** — only give Claude access to the services it needs

---

## Quick Reference

| Step | Action | When |
|------|--------|------|
| Install AWS CLI | `brew install awscli` | Once per machine |
| Configure credentials | `aws configure` | Once per machine |
| Install uvx | `pip install uv` | Once per machine |
| Add server | `claude mcp add --transport stdio aws-mcp -- uvx mcp-proxy-for-aws@latest https://aws-mcp.us-east-1.api.aws/mcp` | Once per machine |
| Restart Claude | `exit` then `claude` | After adding server |
| Verify | `/mcp` inside Claude | When unsure if connected |
| Use it | Natural language prompt mentioning "AWS MCP" | Every time |
