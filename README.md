# AWS Incident Response Automation

**Architecture study · Response** · [Review the monitoring design](https://github.com/Mtolson415/aws_secmon_stack)

Trace a high-severity GuardDuty finding from detection to a proposed response. The first goal is to notify an operator and preserve an audit trail.

```mermaid
flowchart LR
  A[GuardDuty finding] --> B[EventBridge rule]
  B --> C[Lambda handler]
  C --> D[SNS notification]
  C --> E[Audit record]
```

## Walk through a finding

1. Match a finding against the intended account, region and severity criteria.
2. Check the finding ID to avoid sending duplicate notifications.
3. Record the affected resource and notify the operator. Treat resource tagging as an optional, separately authorized action.
4. Test a matching event, an unrelated event and a replay. Compare the notification count and audit records.

**Scope** · This is a design exercise. The Lambda function, EventBridge rule, IAM policies and automated tests remain unimplemented.

[Documentation and options](docs/README.md) · [Risks and next steps](docs/PROJECT-REVIEW.md)

---

[Michael Tolson](https://github.com/Mtolson415) · [Portfolio](https://miketolson.com/)
