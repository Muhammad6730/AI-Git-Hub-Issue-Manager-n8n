# AI GitHub Issue Manager

## Overview

AI GitHub Issue Manager is an n8n-based automation that connects GitHub, OpenAI, JavaScript processing, and Slack. It receives a GitHub event, processes the information through an AI chain, updates an existing GitHub issue, and sends a Slack notification after the update.

## How It Works

1. A GitHub event starts the workflow through the GitHub Trigger.
2. The GitHub event information is passed to the Basic LLM Chain.
3. The connected OpenAI Chat Model performs AI-powered processing of the GitHub information.
4. A JavaScript node processes and formats the AI output.
5. The Edit an Issue node updates an existing GitHub issue.
6. The Slack Send a message node sends a notification after the issue update.

## Workflow Architecture

```text
GitHub Trigger
      ↓
Basic LLM Chain
      ↓
OpenAI Chat Model
      ↓
JavaScript Processing
      ↓
Edit GitHub Issue
      ↓
Slack Notification
```

The OpenAI Chat Model is connected to the Basic LLM Chain as its AI processing model.

## AI-Powered Processing

The Basic LLM Chain receives information from the GitHub event and uses the connected OpenAI Chat Model for AI-powered processing. The resulting output is then passed to JavaScript for additional processing and formatting before the GitHub issue is updated.

## GitHub Issue Automation

The workflow automatically processes GitHub event information and uses the Edit an Issue node to update an existing GitHub issue. The specific fields and content changed by the update depend on the configured workflow.

## Slack Notifications

After the GitHub issue update is completed, the workflow sends a message to Slack. This keeps the connected communication channel informed about the workflow activity without requiring a separate manual notification step.

## Key Features

- GitHub-triggered automation
- AI-powered processing
- OpenAI integration
- JavaScript-based data processing
- Automated GitHub issue updates
- Slack notifications
- n8n workflow orchestration

## Technologies & Integrations

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| GitHub | Workflow trigger and issue management |
| OpenAI | AI-powered processing |
| JavaScript | Data processing and formatting |
| Slack | Notification and communication |

## Use Cases

- Automated GitHub issue handling
- AI-assisted issue processing
- Updating GitHub issues automatically
- Team notifications through Slack
- Connecting GitHub issue workflows with AI and communication tools

## Workflow Screenshot

![AI GitHub Issue Manager](AI%20GitHub%20Issue%20Manager.png)

