# Amazon Q

**Amazon Q** is AWS's family of **generative AI-powered assistants**. It is not one service but a **brand** covering several products for different users: **business users**, **developers / IT**, **analysts** and **contact center agents**.

> Exam shortcut: "**generative AI assistant over company data**" -> **Q Business**. "**AI coding assistant / IDE / troubleshoot AWS**" -> **Q Developer**. "**Natural language questions on BI dashboards**" -> **Q in QuickSight**. "**Real-time agent assistance in contact center**" -> **Q in Connect**. "Build your own foundation-model apps" -> **Bedrock**.

## The Q family

| Product | Audience | What it does |
|---|---|---|
| **Amazon Q Business** | **Employees** | Chat assistant that answers questions, summarizes and generates content from **your company data** (**RAG**) |
| **Amazon Q Developer** | **Developers, IT, ops** | **Coding assistant** and **AWS expert**: code suggestions, chat, **transformation**, troubleshooting, cost and architecture help |
| **Amazon Q in QuickSight** | **Business analysts** | **Natural-language** questions on data, **generative BI** (dashboards, executive summaries, data stories) |
| **Amazon Q in Connect** | **Contact center agents** | **Real-time recommendations** and answers during customer calls and chats |
| **Amazon Q in AWS Supply Chain** | **Supply chain planners** | Answers questions on supply chain data and risks |

## Amazon Q Business

- **Fully managed, no ML expertise** or model management needed. Powered by models on **Bedrock**.
- **Connectors** (40+) to company data: **S3, SharePoint, Salesforce, Confluence, Slack, Google Drive, Jira, ServiceNow, databases**, plus **web crawler**, using an **index** with **retriever**.
- **Respects permissions**: users only see answers from data they are **authorized** to access (**ACLs** synced from the source, **IAM Identity Center** for authentication).
- **Guardrails / admin controls**: block topics or words, restrict to **enterprise data only**, or allow **model knowledge**.
- **Plugins** and **actions** to act on other apps (create a Jira ticket, post a message).
- **Cited sources** in answers to reduce hallucination.
- **Amazon Q Apps**: users build lightweight **generative AI apps** with natural language.
- **Q Business Pro / Lite** subscriptions per user, plus **index** capacity charge.

## Amazon Q Developer

| Capability | Detail |
|---|---|
| **Code suggestions** | Inline **completions** in **IDEs** (VS Code, JetBrains, Visual Studio) and the **CLI** |
| **Chat** | In the **IDE** and the **AWS Management Console** |
| **Agents** | **/dev** (implement features), **/test**, **/review**, **/doc** |
| **Code transformation** | **Upgrade Java** versions (8 -> 17/21), **.NET** porting, with minimal manual effort |
| **Security scanning** | Finds **vulnerabilities** in code and suggests fixes |
| **AWS expertise** | Explains services, best practices, **Well-Architected** guidance, **cost** questions |
| **Console troubleshooting** | **Diagnose errors** and **network connectivity** issues, analyze **CloudWatch** and **Cost Explorer** data |
| **Customization** | Tailor suggestions to your **private code repositories** (Pro tier) |

- **Free tier** (limited, with **AWS Builder ID**) and **Pro tier** (per user per month, **IAM Identity Center**).
- Pro tier: **no use of your content to train** the service, **IP indemnity** and **reference tracking** for open-source similarity.
- Successor to **Amazon CodeWhisperer**.

## Amazon Q in QuickSight

- Ask **natural-language questions** about data (**topics** configured by authors).
- **Generative BI**: build **visuals**, **calculated fields**, **executive summaries**, and **data stories**.
- Included in **QuickSight** Pro-level user roles.

## Amazon Q in Connect

- Detects customer **intent** in real time in a **call or chat** and gives the agent **suggested responses and actions**.
- Pulls answers from **knowledge bases** (S3, Salesforce, ServiceNow, etc.).
- Evolved from **Wisdom** / **Connect Wisdom**.

## Security and privacy

- **IAM** and **IAM Identity Center** for access, **KMS** for encryption, **CloudTrail** for auditing, **VPC endpoints** (PrivateLink) supported for some products.
- Q Business **never trains** on your data. Answers respect **source permissions**.

## Amazon Q vs related services

| Service | Purpose |
|---|---|
| **Amazon Q** | **Ready-made** assistants (**no building**) |
| **Amazon Bedrock** | **Build your own** generative AI apps with **foundation models**, **Knowledge Bases**, **Agents**, **Guardrails** |
| **Amazon SageMaker** | **Build, train and deploy** your own **ML models** |
| **Amazon Kendra** | **Intelligent enterprise search** (ML). Q Business can use it as a retriever |
| **Amazon Lex** | **Chatbot** builder (intents, slots) |
| **Amazon CodeGuru** | **Automated code review** and profiling. Q Developer is broader |
| **Amazon CodeWhisperer** | **Previous name** of the coding assistant, now **Q Developer** |

## Quick reference (exam)

- **Q = prebuilt gen-AI assistants**. **Bedrock = build your own**.
- **Q Business** = chat over **company data** with **connectors**, **respects user permissions**, **cited sources**.
- **Q Developer** = **coding assistant** (IDE, CLI, console), **Java upgrade**, **security scans**, **AWS troubleshooting**. Formerly **CodeWhisperer**.
- **Q in QuickSight** = **natural language BI**. **Q in Connect** = **agent assist**.
- Authentication through **IAM Identity Center**. Your data is **not used to train** the models.
