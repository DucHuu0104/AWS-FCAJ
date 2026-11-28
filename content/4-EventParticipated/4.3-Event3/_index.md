---
title: "Cloud Mastery"
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

**Location**: AWS Event Hall, 26th floor, Bitexco Tower, Ho Chi Minh City  

**Time**: 9AM - 12AM, Saturday, November 14, 2026  

## **Event Objectives**

* Explore AWS AI/ML, from traditional ML and foundation models to end-to-end agent workflows on **Amazon Bedrock AgentCore**.
* Learn to build an **IT Assistant** with the Strands Agents SDK, RAG, and AgentCore Memory. [Strands Agents](https://aws.amazon.com/blogs/opensource/introducing-strands-agents-an-open-source-ai-agents-sdk/)
* Scope who can use the agent and what it can access with **AgentCore Identity**. Apply **Bedrock Guardrails** for AI safety, governance, and content control. [AgentCore authentication](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-oauth.html)
* Trace model and tool calls and monitor latency and errors with **AgentCore Observability** and **Amazon CloudWatch**. [Agent observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)
* Measure **cost per successful task** when choosing models and setting token and tool-call limits. Improve **reliability** with timeouts, capped retries, and fallbacks. [Cost optimization](https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/cost-optimization.html) · [Tool failure handling](https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/agentops04-bp03.html)


## **Program Structure & Key Highlights**

### **Introduction — From Prototype to Production**

A prototype shows that an AI agent can complete a defined task with a model and a set of tools. Preparing it for production adds questions about who can use it, what data it can access, and how it should respond when a dependency fails. The same test cases can help teams check whether the agent meets their quality, reliability, and cost targets.

The workshop opened with networking and an overview of AWS AI/ML. The Amazon SageMaker segment covered data preparation, training, deployment, and model monitoring.

### **Live Demo — IT Assistant on Amazon Bedrock AgentCore**

The live demo featured an **IT Assistant** built with **Amazon Bedrock AgentCore**. A typical use case is helping an employee find the steps to request VPN access. With retrieval-augmented generation (RAG), the assistant can look up the relevant internal guide, summarize the steps, and cite the source.

Test the assistant with both documented procedures and requests the IT guides do not cover. Check that it cites the right guide when it can answer and identifies missing information when it needs to ask a follow-up or refer the user to IT support.

### **Design the agent workflow with Strands Agents and AgentCore Memory**

A version built with the **Strands Agents SDK** could expose IT documentation search as a read-only tool. The developer defines the task and the available tools, and the model decides when to call them. For a follow-up such as “Where do I submit the request?”, **AgentCore Memory** can carry forward the context of the VPN request. The retrieval step supplies the guidance that supports the new answer. [AWS documentation on AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)

### **Set access and content controls for production**

For the IT Assistant, **AgentCore Identity** helps distinguish who can use the assistant from what it can access while processing a request. Limit its permissions to the IT documents and tools it needs. Use **Bedrock Guardrails** to enforce the application's content policy, and test both permitted requests and requests the policy should block.

### **Monitor failures, reliability, and cost**

With **AgentCore Observability** in **Amazon CloudWatch**, a trace can show whether retrieval, a model call, or an external tool caused a slow or failed request. If a tool stops responding, a timeout and a limited retry policy keep the request from waiting indefinitely. If the failure persists, the agent can explain what it could verify and what remains unavailable.

To compare two configurations, run the same questions and record the rate of correct, sourced answers, response time, and cost per correctly completed task. Model choice and limits on tokens and tool calls can then be tuned against those results.

## **Key Learnings**

* Amazon SageMaker provides a **complete ML platform**, significantly reducing operational complexity.  
* Choosing the right foundation model requires balancing **capability, cost, and specific use cases**.  
* **Prompt engineering is a core skill** that directly impacts output quality.  
* RAG is critical for GenAI applications that rely on **internal or frequently changing data**.  
* AI safety and governance must be **designed from the beginning**, not added later.


## **Applications to Work**

* Build **RAG-based GenAI applications** using Amazon Bedrock for internal documentation or knowledge systems.  
* Develop reusable **prompt templates and best practices**.  
* Integrate **Bedrock Guardrails** into GenAI applications to ensure safety and compliance.


## **Event Experience**

This was one of the most hands-on AI workshops I have attended.  
The **IT Assistant demo on Amazon Bedrock AgentCore** helped me connect GenAI concepts to a familiar problem, helping employees with IT requests.

* The most useful takeaway was seeing how an AI assistant can break an IT request into steps and use the tools available to it.  
* Understanding Guardrails increased my confidence in controlling AI-generated content in real-world applications.

## **Key Takeaways**

* **RAG is the bridge between GenAI and enterprise data**: It enables AI systems to use internal knowledge without costly retraining.  
* **Prompt engineering is an art and a discipline**: Small changes can drastically alter outcomes.  
* **AI security and safety are non-negotiable**: Guardrails should be the first component, not an afterthought, in GenAI system design.

### **Event Photos**

![Presentation slide on authorization in Bedrock AgentCore Gateway](/images/4-Event/Event-3/3.1.jpg)

![Group selfie in the Community Day event hall](/images/4-Event/Event-3/3.2.jpg)

![Audience watching a presentation at Community Day](/images/4-Event/Event-3/3.3.jpg)

![Community Day group photo at the AWS venue](/images/4-Event/Event-3/3.4.jpg)
