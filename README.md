# AWS Incident Response Automation

## What this project is
This project documents a simple incident response workflow in AWS using native services.

## Example incident
A suspicious action is detected, such as:
- Root account usage
- High-severity GuardDuty finding
- Unauthorized API activity

## How the response works
1. A security event is detected (GuardDuty or Security Hub)
2. EventBridge captures the event
3. A Lambda function is triggered
4. The response:
   - Sends a notification (SNS or email)
   - Tags the affected resource
   - Records the action for audit purposes

## Why this matters
Automated incident response reduces response time, limits blast radius, and enforces consistent handling of security events.

## Current status and learning guides

README-only incident-response concept; no Lambda, EventBridge, IAM, infrastructure, or tests are implemented.

- [Documentation and options](docs/README.md)
- [Review, risks, and completion sequence](docs/PROJECT-REVIEW.md)

Maintain these guides with changes to setup, APIs, dependencies, decisions, and measured results.
