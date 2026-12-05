# Amazon CodeWhisperer (now Amazon Q Developer)

**Amazon CodeWhisperer** was AWS's **AI coding companion** that generated **real-time code suggestions** in the IDE based on comments and existing code. In **April 2024** it was **merged into Amazon Q Developer**, so it is no longer sold as a separate product.

> Exam shortcut: "**AI code generation / code suggestions in the IDE**" -> **CodeWhisperer** (older wording) / **Amazon Q Developer** (current). "**Automated code review and profiling**" -> **CodeGuru**.

## What it did

| Capability | Detail |
|---|---|
| **Code suggestions** | **Single-line to full-function** completions from **comments** and surrounding code |
| **Languages** | Python, Java, JavaScript, TypeScript, C#, Go, Rust, PHP, SQL, shell and more |
| **IDEs** | **VS Code, JetBrains, Visual Studio, AWS Cloud9, Lambda console**, **JupyterLab**, SageMaker Studio, CLI |
| **Security scans** | Finds **vulnerabilities** (OWASP top 10, CWE, hardcoded credentials) and suggests fixes |
| **Reference tracker** | Flags suggestions **similar to open-source code**, shows the **license** and **repository** |
| **Customization** | Tailor suggestions to your **internal libraries and APIs** (Professional tier) |

## Tiers

| Tier | Detail |
|---|---|
| **Individual** | **Free**, sign in with an **AWS Builder ID**, no AWS account needed |
| **Professional** | **Paid** per user, **IAM Identity Center**, admin controls, **customization**, higher scan limits |

## Security

- **Professional tier**: your content is **not used to train** the service.
- Optional **opt-out** of content sharing for the **Individual** tier.
- Access via **IAM Identity Center** (Pro) or **AWS Builder ID** (Individual).

## CodeWhisperer vs related services

| Service | Purpose |
|---|---|
| **CodeWhisperer** | **Code generation** in the IDE. **Now part of Q Developer** |
| **Amazon Q Developer** | **Successor**: CodeWhisperer **plus** chat, agents, **Java upgrade**, **AWS troubleshooting** |
| **CodeGuru Reviewer** | **Automated code review** of pull requests (bugs, best practices) |
| **CodeGuru Profiler** | **Runtime profiling**, finds **expensive** lines of code |
| **GitHub Copilot** | **Third-party** equivalent (not AWS) |

## Quick reference (exam)

- CodeWhisperer = **AI code suggestions** from **comments and context**, plus **security scans** and **reference tracking**.
- **Renamed / merged into Amazon Q Developer** (2024).
- **Individual** tier free with **Builder ID**. **Professional** tier uses **IAM Identity Center**.
- **CodeGuru** = review and profile **existing** code. **CodeWhisperer / Q Developer** = **write** code.
