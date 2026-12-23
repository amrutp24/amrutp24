# Amrut Pagidipally

Senior CloudOps and DevOps engineer in Texas. AWS Community Builder since March 2026.

AWS, GCP and Terraform for the day job. Outside of it I poke at new releases, break things in my own account, and write about what I find. One of those posts pointed out a gap in the Lambda developer guide, and AWS added the missing page eight days later. Lately I've been working with Lambda durable functions and Bedrock AgentCore, and writing Terraform providers for services that didn't have one.

Site: [amrutp24.github.io](https://amrutp24.github.io/)

### Selected writing

- [I wrote a linter for a bug that can't be unit tested](https://amruteng.medium.com/i-wrote-a-linter-for-a-bug-that-cant-be-unit-tested-e296245eb39d) (Medium, Sep 2026)
- [I blogged about an AWS docs gap. Eight days later, AWS closed it.](https://amruteng.medium.com/i-blogged-about-an-aws-docs-gap-eight-days-later-aws-closed-it-f335d81d8a7e) (Medium, Aug 2026)
- [I put an embedding model in a Lambda container. A year later, here's what I got wrong.](https://amruteng.medium.com/i-put-an-embedding-model-in-a-lambda-container-a-year-later-heres-what-i-got-wrong-bcc1dc6995f4) (Medium, Aug 2026)
- [AWS says a production agent is now two API calls. I tested that.](https://builder.aws.com/content/3BnCQ3tNlxDCGakjdtowPexN1dJ/aws-says-a-production-agent-is-now-two-api-calls-i-tested-that) (AWS Builder Center, Jul 2026)

Everything else is on [Medium](https://amruteng.medium.com) and [AWS Builder Center](https://builder.aws.com/community/@apagidip).

### Terraform providers

- [fireworks](https://registry.terraform.io/providers/amrutp24/fireworks/latest): GPU inference deployments, datasets and fine-tuning jobs on Fireworks AI. It's the only Fireworks provider on the Terraform Registry.
- [dataiku](https://registry.terraform.io/providers/amrutp24/dataiku/latest): projects, code environments, connections, users and groups in a Dataiku DSS instance.

### Terraform modules

- [durable-agent-pipeline](https://registry.terraform.io/modules/amrutp24/durable-agent-pipeline/aws/latest) (AWS): human-in-the-loop AI agent pipeline on Lambda durable functions, including the IAM grants durable functions need.
- [event-driven-sre](https://github.com/amrutp24/terraform-aws-event-driven-sre) (AWS): turns Prometheus and Datadog alerts into automated remediation on EKS. A Step Functions runbook degrades, restarts or scales the service, checks the alert clears, and hands off to a person if it doesn't.
- [pubsub-bq-pipeline](https://registry.terraform.io/modules/amrutp24/pubsub-bq-pipeline/google/latest) (Google Cloud): ingestion from Pub/Sub through Cloud Run into BigQuery, with OIDC push auth, dead-lettering and alerting. Example app in [gcp-pubsub-to-bq](https://github.com/amrutp24/gcp-pubsub-to-bq).
- [dss](https://registry.terraform.io/modules/amrutp24/dss/aws/latest) (AWS, Google Cloud, Azure): runs Dataiku DSS on EC2, Compute Engine or an Azure VM, with the same inputs on each. [dss-bootstrap](https://registry.terraform.io/modules/amrutp24/dss-bootstrap/null/latest) renders the install script they share.

### Tools

- [toil-radar](https://github.com/amrutp24/toil-radar): estimates how much time a team loses to toil from git history and GitHub Actions, and ranks what to automate first. `pip install toil-radar`
- [replayguard](https://github.com/amrutp24/replayguard): determinism checker for Lambda durable functions. Static analysis for Python, TypeScript, Java and Rust, plus a harness that runs a handler twice under different clocks and compares the results.
- [scp-preflight](https://github.com/amrutp24/scp-preflight): tests an AWS service control policy against your workloads before you attach it. You list what roles must and must not be able to do, and it runs each case through the IAM policy simulator in CI.

### Certifications

| | |
|---|---|
| Google Cloud | Professional Cloud Architect, Associate Cloud Engineer |
| Linux Foundation | Certified Kubernetes Administrator, Prometheus Certified Associate |
| HashiCorp | Terraform Associate |
| Microsoft | Azure Fundamentals |

Badges are on [Credly](https://www.credly.com/users/amrut-pagidipally).

### Contact

[LinkedIn](https://www.linkedin.com/in/amrut-pagidipally-bb4244180/), [Medium](https://amruteng.medium.com), [AWS Builder Center](https://builder.aws.com/community/@apagidip), or amrut.pagidipally@gmail.com
