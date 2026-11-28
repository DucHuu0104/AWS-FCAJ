---
title: "Buildrathon Kickoff: Code the Future with CMC Global"
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---
**Location**: AWS Event Hall, L26 Bitexco Tower, HCMC  
**Time**: 9AM - 12AM Saturday, September 26, 2026

## **Event Objectives**

- **Exploring Generative AI & AI Agents:** Broaden knowledge of AWS Cloud, emerging Agentic AI trends, and how leading enterprises implement AI to address real-world business challenges.
- **Hands-on Practice:** Strengthen technical expertise by designing and developing AI Agent solutions under the guidance of industry experts.
- **Meaningful Networking:** Expand professional connections, exchange insights, and discover potential collaborators with a shared passion for Cloud & AI technologies.

## **Speaker List**

* **Thien Lu** – Program manager FCAJ
* **Truong Bui** – Tech Lead CMC Global
* **Phong Pham** – Program manager FCAJ

## **Key Highlights**

### **The Thinking Behind Building The Bot**

* The discussion with CMC Global connected agent architecture to everyday business decisions.
* A team building a support assistant, for example, needs to decide which documents it can consult and whether it can take action on a user's behalf.
* Looking up a policy requires access to the right text.
* Submitting a request also requires the necessary information, permission to act, and a way for the user to check what will be submitted.
* Two requests that look similar in a chat window can therefore require quite different designs.

### **Working through the AI Agent Challenge**

* The mentor-supported mini challenge brought together prompt engineering, retrieval-augmented generation (RAG), and knowledge bases on AWS.
* Each contributes something different to a response.
* The knowledge base supplies the reference material, retrieval selects passages relevant to the user's question, and the prompt tells the model how to use those passages.
* Examining the sample challenges made this distinction useful: a wrong answer gives the team several specific things to inspect before it changes the prototype.

#### **Separate a retrieval problem from a prompt problem**

* If the assistant gives the wrong duration, I would first inspect the passage it received.
* A passage about the kickoff describes a single event.
* The season announcement describes the whole program.
* If retrieval selects the former, I would improve how the documents are labeled or selected.
* If the correct announcement reaches the model and the answer still confuses the two, I would revise the instruction to distinguish the kickoff from the season.
* That order of investigation makes each change easier to evaluate.

#### **Test the limits of the available information**

* I would keep three examples for the team to rerun after a change:
  * **A documented question.** Ask for the length of the season and check both the answer and its supporting passage.
  * **An ambiguous question.** Ask “How long is the event?” and check whether the assistant clarifies which event the user means.
  * **A missing detail.** Ask for the maximum team size when the supplied announcement gives no limit. A useful response identifies the missing detail and directs the participant to the organizers.
* Together, these cases show whether the assistant can answer, clarify, and recognize a gap in its evidence.
* Keeping the same questions between runs also makes feedback from a mentor easier to act on.

### **How to build an AI Agent**

#### **Define the job and its boundaries**

* **Start with a specific outcome.** An internal IT support agent could answer policy questions and help employees open support tickets. For a policy question, the expected output is an answer backed by a source. For a ticket, the expected output is a preview for the employee to confirm, followed by a ticket ID after submission.
* **Specify what the agent can read and do.** Give it access to approved support documents and only the tools the job needs. The application checks the employee's permissions and required fields before submitting a ticket. The agent asks for missing information, and requests that require administrator privileges go to the IT team.
* **Define when the agent hands the request over.** If the documents do not answer a policy question or the ticket system repeatedly fails, the agent stops and explains what it could verify or complete. The employee can then take the next step.

#### **Put the main components together**

* **Model and instructions.** The model interprets the request and chooses the next step. The instructions define when to search documents, ask a follow-up question, propose a ticket, or return an answer.
* **Knowledge base and tools.** The knowledge base supplies relevant policy excerpts. Each tool has a specific purpose and defined inputs. For example, the ticket tool needs a category, title, and description, and returns a ticket ID or an error.
* **Execution logic and task state.** The application checks each proposed tool call, executes it when conditions are met, and returns the result to the model. It tracks whether the employee has confirmed the ticket and whether it was submitted, so a follow-up or retry does not create a duplicate.

#### **Control and measure the cost**

* **Route requests by complexity.** Answer a routine policy question with a document lookup and one model call. Use a lower-cost model for requests it handles reliably in testing. Reserve a more capable model for requests that need to compare multiple policies or resolve ambiguity.
* **Limit repeated work.** Send only relevant excerpts and necessary conversation context. Reuse stable lookup results for users with the same access rights and refresh them when the source changes. Set limits for tokens, tool calls, retries, and total runtime per request.
* **Track cost per successfully completed request.** Divide the total cost of model calls, retrieval, and tool execution by the number of requests completed correctly. Compare that figure with the success rate and response time on the same set of requests before adopting a cheaper configuration.

### **What the career discussions added**

* The Q&A covered cloud careers, certifications, and the Buildrathon itself.
* Participants also had the opportunity to speak one-on-one with CMC Global recruiters and meet potential teammates.
* For me, this gave the technical exercise a second purpose.
* A small prototype can become a concrete way to discuss what I contributed, which technical choice I made, and what evidence led me to change it.

## **Key Learnings**

* Decide what the agent can read or do, and specify the information, permissions, and user review needed for actions.
* Inspect the retrieved passage and the prompt separately when troubleshooting an answer grounded in a knowledge base.
* Reuse test cases with documented answers, ambiguous questions, and missing details to measure the effect of each revision.
* Bring the original question, retrieved passage, and generated answer to mentor, team, or career conversations so you can explain and verify a technical decision.
* Define a clear job for the AI Agent, then choose the model, knowledge base, and tools it needs. Measure cost per correctly completed request alongside quality and response time.

## **Applications to Work**

* Apply AI-DLC to the current workflow to reduce planning, design, and review time.

* Use Amazon Q Developer to accelerate coding, architecture, and testing.

* Use KIRO for projects requiring rapid prototyping or high visual clarity.

* Establish clear workflows \+ record reasoning to ensure quality control when AI has deep involvement in SDLC.

* Prototype an internal IT support agent that answers from approved documents and asks for confirmation before submitting tickets. Compare model configurations on the same test cases before expanding the prototype.

## **Event Experience**

The session provided a clear perspective on how GenAI is reshaping software engineering.  
The speakers offered practical methodologies, modern tools, and applicable approaches for projects of any scale.  
The combination of Amazon Q Developer and KIRO delivers a complete picture of AI-driven development – from enterprise workflows to prototype builds.

The Buildrathon challenge helped me see how a single goal shapes the whole agent. For a support request, I can sketch the path from finding the right policy to preparing a ticket the employee can review. That exercise gave me concrete decisions to consider, including what information the agent needs, when a person should step in, and how to track the cost of getting a correct result.

### **Some photos from the event**

![Group selfie in front of the event poster](/images/4-Event/Event-2/1.1.jpg)

![Group selfie at the Buildrathon Kickoff](/images/4-Event/Event-2/1.2.jpg)

![Selfie inside the event hall](/images/4-Event/Event-2/1.3.jpg)

![Group photo of Buildrathon Kickoff attendees](/images/4-Event/Event-2/1.4.jpg)

![Audience seated in the Buildrathon Kickoff event hall](/images/4-Event/Event-2/1.5.jpg)
