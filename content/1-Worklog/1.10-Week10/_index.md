---
title: "Week 10 Worklog"
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### OBJECTIVES IN WEEK 10

- Design a backend that combines keyword matching and semantic retrieval.
- Practice integrating Amazon S3, AWS Lambda, DynamoDB, and API Gateway.
- Automate serverless deployments with AWS CodePipeline and use CloudWatch and X-Ray to investigate failures.

### TASKS OF WEEK 10

| Day | Task | Start Date | Completion Date | References |
| :---: | --- | :------------- | :------------------ | --- |
| 2 | Hybrid Search design<br>- Examine retrieval based on keywords and vectors.<br>- Outline how each retriever produces candidate results and how the backend merges them. | 23/11/2026 | 24/11/2026 | [Hybrid search paper](https://arxiv.org/pdf/2408.09236)<br>[OpenSearch hybrid search](https://aws.amazon.com/vi/blogs/big-data/hybrid-search-with-amazon-opensearch-service/) |
| 3 | Lab 22 — Lambda, S3, and DynamoDB<br>- Configure Lambda to resize images in response to an S3 event.<br>- Write records to DynamoDB from Lambda, review the execution role, and clean up the lab resources after testing. | 24/11/2026 | 24/11/2026 | [Lab 22](https://000078.awsfcaj.com/en/1-introduce/) |
| 4 | Lab 23 — Connect the frontend to API Gateway<br>- Set up the sample frontend and provide Lambda-backed API operations to read, write, and delete DynamoDB records.<br>- Set up CORS and verify API calls through Postman and the frontend. | 25/11/2026 | 25/11/2026 | [Lab 23](https://000079.awsfcaj.com/en/1-introduce/) |
| 5 | Team meeting and Workshop review<br>- Meet with the team to review the Workshop requirements and agree on the main workflow.<br>- Review initial results and discuss blockers with the team.<br>- Conduct a final review of the implementation, architecture, and hands-on instructions.<br>- Run a demo of the main workflow, gather feedback, and finalize any remaining adjustments. | 26/11/2026 | 26/11/2026 | [Workshop guide]({{< relref "/5-Workshop" >}}) |
| 6 | Labs 24–25 — CI/CD and serverless observability<br>- Create pipelines from the source repository for the AWS SAM backend and frontend, then check a deployment.<br>- Investigate errors through CloudWatch logs, metrics, and alarms, and trace requests using X-Ray. | 27/11/2026 | 27/11/2026 | [Lab 24 — CodePipeline](https://000084.awsfcaj.com/en/2-build-sam-pipeline/)<br>[Lab 25 — CloudWatch and X-Ray](https://000085.awsfcaj.com/en/1-preparation/) |
| 7 | Supplementary review — Retrieval results<br>- Contrast the results of an exact-keyword query and a paraphrased query to identify when each search approach is helpful. | 28/11/2026 | 28/11/2026 | [OpenSearch hybrid search](https://aws.amazon.com/vi/blogs/big-data/hybrid-search-with-amazon-opensearch-service/) |
| 7 | Supplementary review — Deployment and tracing<br>- Revisit the pipeline run and determine which logs and trace would help diagnose a failed request. | 28/11/2026 | 28/11/2026 | [Lab 24](https://000084.awsfcaj.com/en/2-build-sam-pipeline/)<br>[Lab 25](https://000085.awsfcaj.com/en/1-preparation/) |

### LEARNING OUTCOMES IN WEEK 10

1. Explain how keyword and semantic retrieval contribute to a Hybrid Search prototype.
2. Connect a serverless frontend and backend, including the API Gateway CORS configuration.
3. Describe how a commit moves through CodePipeline and how CloudWatch and X-Ray help diagnose the resulting application.
4. Complete the Workshop.
