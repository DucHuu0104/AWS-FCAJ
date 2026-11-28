---
title: "Week 12 Worklog"
weight: 2
chapter: false
pre: " <b> 1.12. </b> "
---

### OBJECTIVES IN WEEK 12

- Plan the move of RAG to AWS with Amazon RDS for PostgreSQL, pgvector, and Amazon Bedrock.
- Define repeatable infrastructure with Terraform and practice IAM controls for AWS resource usage.
- Set up network and application monitoring with VPC Flow Logs, Grafana, and CloudWatch.

### TASKS OF WEEK 12

| Day | Task | Start Date | Completion Date | References |
| :---: | --- | :------------- | :------------------ | --- |
| 2 | Plan the RAG migration to AWS<br>- Outline how documents, embeddings, and text search will move to PostgreSQL with pgvector.<br>- Determine which components will invoke the language model through Amazon Bedrock. | 07/12/2026 | 07/12/2026 | [Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/)<br>[pgvector](https://github.com/pgvector/pgvector)<br>[Amazon Bedrock](https://aws.amazon.com/bedrock/) |
| 3 | Labs 30–32 — IAM, network logs, and Grafana<br>- Apply IAM limits based on region, EC2 instance type, and EBS volume settings.<br>- Turn on VPC Flow Logs to analyze network traffic and build a sample Grafana view of AWS metrics. | 08/12/2026 | 09/12/2026 | [Lab 30 — IAM governance](https://000064.awsfcaj.com/vi/1-preparation/)<br>[Lab 31 — VPC Flow Logs](https://000074.awsfcaj.com/vi/1-introduce/)<br>[Lab 32 — Grafana](https://000029.awsfcaj.com/vi/1-introduce/) |
| 5 | Planned — Terraform deployment<br>- Describe the RAG infrastructure in Terraform and examine the plan before deploying.<br>- Check connectivity, data retrieval, and model invocations in the AWS environment. | 10/12/2026 | 10/12/2026 | [Terraform AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)<br>[Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/) |
| 6 | Planned — Lab 33 on CloudWatch<br>- Study metric expressions, Logs Insights, and the use of metric filters.<br>- Create alarms and a dashboard for diagnosing post-deployment issues. | 11/12/2026 | 11/12/2026 | [Lab 33 — CloudWatch](https://000036.awsfcaj.com/vi/1-introduce/) |
| 7 | Planned supplementary review — Governance<br>- Examine the IAM controls required to restrict resource creation while testing. | 12/12/2026 | 12/12/2026 | [Lab 30](https://000064.awsfcaj.com/vi/1-preparation/) |
| 7 | Planned supplementary review — Migration readiness<br>- Check the Terraform changes, compare sample RAG responses, and examine monitoring signals before confirming migration readiness. | 12/12/2026 | 12/12/2026 | [Terraform AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)<br>[Lab 33](https://000036.awsfcaj.com/vi/1-introduce/) |

### LEARNING OUTCOMES IN WEEK 12

1. Verify the RAG design on AWS with PostgreSQL and pgvector for retrieval and Bedrock for generation.
2. Describe a repeatable infrastructure deployment with Terraform and permissions that limit resource creation.
3. Distinguish what to investigate in VPC Flow Logs, Grafana, and CloudWatch.
