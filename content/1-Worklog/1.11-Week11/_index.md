---
title: "Week 11 Worklog"
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### OBJECTIVES IN WEEK 11

- Connect Hybrid Search to a language model to answer questions in a RAG workflow.
- Practice deploying a serverless application with AWS SAM.
- Work through data preparation and XGBoost deployment in SageMaker, and explore AI coding tools in VS Code.

### TASKS OF WEEK 11

| Day | Task | Start Date | Completion Date | References |
| :---: | --- | :------------- | :------------------ | --- |
| 2 | Bring Hybrid Search into a RAG workflow<br>- Outline how relevant passages move from the retriever to the model.<br>- Design the chat flow around those passages to support answers to natural-language questions. | 30/11/2026 | 30/11/2026 | [RAG paper](https://arxiv.org/pdf/2005.11401)<br>[AWS RAG overview](https://aws.amazon.com/what-is/retrieval-augmented-generation/) |
| 3 | Labs 26–27 — API Gateway and AWS SAM<br>- Set up the sample frontend and check API requests through Postman.<br>- Build the Lambda and API Gateway backend with AWS SAM, test the sample ride-time and photo-processing features, and then clean up the resources. | 01/12/2026 | 01/12/2026 | [Lab 26 — Frontend and API Gateway](https://000135.awsfcaj.com/en/1-front-end-deployment/)<br>[Lab 27 — AWS SAM](https://000066.awsfcaj.com/vi/1-introduce/) |
| 4 |  Immersion Day<br>- Process features in SageMaker Data Wrangler and export the prepared dataset.<br>- Work through training, tuning, deployment, and evaluation of an XGBoost model. | 02/12/2026 | 02/12/2026 | []() |
| 5 | RAG testing and refinement<br>- Run tests against the collected documents and check the generated answers against retrieved passages.<br>- Examine cases in which retrieval returns irrelevant or incomplete information. | 03/12/2026 | 03/12/2026 | [AWS RAG overview](https://aws.amazon.com/what-is/retrieval-augmented-generation/)<br>[RAG paper](https://arxiv.org/pdf/2005.11401) |
| 6 | Lab 29 — AWS Toolkit and AI coding tools<br>- Study how to install and authenticate AWS Toolkit in VS Code.<br>- Examine how Amazon Q and the lab's CodeWhisperer material can assist with coding. | 04/12/2026 | 04/12/2026 | [Lab 29 — AWS Toolkit](https://000087.awsfcaj.com/vi/1-introduce/) |
| 7 | Supplementary review — RAG and SageMaker<br>- Revisit the RAG evaluation cases and distinguish the checks for retrieval, response generation, and model evaluation. | 05/12/2026 | 05/12/2026 | [AWS RAG overview](https://aws.amazon.com/what-is/retrieval-augmented-generation/)<br>[]() |

### LEARNING OUTCOMES IN WEEK 11

1. Explain how a language model uses results from Hybrid Search to answer questions in a chat interface.
2. Deploy and test a sample serverless stack with AWS SAM.
3. Prepare features and evaluate an XGBoost deployment in SageMaker.
4. Identify where AWS Toolkit and AI coding assistance fit into a VS Code workflow.
