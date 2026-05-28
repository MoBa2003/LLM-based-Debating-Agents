# LLM-based-Debating-Agents# 🗣️ LLM-Based Debating Agents

![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![AI Agents](https://img.shields.io/badge/AI-Agents-green.svg)
![LLM](https://img.shields.io/badge/LLM-Debate%20System-purple.svg)

## 📖 Project Overview
This project implements an advanced automated debate system powered by Large Language Models (LLMs). The core concept revolves around setting up two distinct AI agents with opposing ideologies to debate a chosen topic. 

The entire process is orchestrated using a structured state graph pipeline where the agents exchange arguments, followed by a rigorous evaluation from a panel of independent AI judges, and finally, a comprehensive analysis of the debate statistics. All execution results for various topics are thoroughly documented in the accompanying Jupyter Notebook.

## ⚙️ Architecture & Workflow

The debate follows a strict, state-graph-based pipeline:
1. **Topic Selection**: A controversial or complex topic is fed into the system.
2. **Debate Execution**: 
   - Two agents represent opposing sides.
   - The debate consists of **5 turns per agent**, resulting in a total of **10 claims**.
3. **Evaluation**: Three independent judges review the entire transcript.
4. **Conclusion**: A final node aggregates the results and generates a structured report.

### 🤖 Agent Roles & Models
To ensure diversity in reasoning, tone, and argument structure, different models were strategically assigned to different roles:
* **Agent A**: `o3-mini`
* **Agent B**: `gpt-4.1-mini`
* **Panel of 3 Judges**: `gpt-5-mini` (Utilized for superior accuracy, depth of analysis, and neutrality).
* **Final Conclusion Node**: `gpt-5-mini`

## 🧠 Prompt Engineering Methodology
A highly structured prompt engineering approach was utilized to maintain the quality, constraints, and stylistic requirements of the debate. The system incorporates the following techniques:
- Role & Task Specification
- Context Provisioning & Input Variable Usage
- Multi-step Instructions
- Output Formatting & Length Constraints
- Tone/Style Control & Prohibited-Content Rules
- Memory Integration & Avoiding Redundancy
- Conditional Behavior & Capability Tagging
- Single-shot Examples & Strict Parsing Enforcement

## ⚖️ Evaluation System
Once the 10 claims are exchanged, the system shifts to the evaluation phase:
- **3 Independent Judges**: Each judge independently reviews the debate transcript, scores the agents based on predefined criteria, and provides a concise rationale for their decision.
- **Final Conclusion Node**: This node is responsible for:
  - Announcing the final winner based on the judges' majority vote.
  - Reporting debate statistics (total claims, number of attacks, defenses, and questions).
  - Providing an overall quality analysis of the debate.

## 📊 Case Study & Results

**Debate Topic:** Communism vs. Capitalism  
**Core Question:** *Which system better succeeds in individual freedom, social justice, and economic efficiency?*

### 🏆 Outcome
* **Winner:** Capitalism (Unanimous decision: 3 - 0 by the judges)

### 📈 Debate Statistics
* **Total Claims:** 10
* **Attacks:** 4
* **Defenses:** 1
* **Questions:** 0
* **Sourcing:** Limited but present direct references to sources.

### 💡 Key Decisive Factors
According to the final node's analysis, Capitalism won due to:
1. Strong references to historical evidence highlighting the concentration of power and limited freedoms in communist systems.
2. Emphasis on legal guarantees, codified laws, and predictable rules protecting individual freedom.
3. Direct, effective responses to communist arguments, focusing on innovation and social mobility as advantages of free markets.

**Crucial Claims:**
* **Claim 2:** Capitalism attacks bureaucratic control and the limits placed on freedom in communism.
* **Claim 4:** Emphasis on historical repression vs. capitalism’s role in creating opportunities.
* **Claim 10:** Highlighting the superiority of codified laws for predictability and preventing arbitrary rule.

*While Communism heavily emphasized equality and collective governance, it was evaluated as weaker in providing practical evidence and addressing historical challenges.*

## 🚀 Getting Started
To view the debates, architecture, and model outputs, explore the main Jupyter Notebook included in this repository. Ensure you have the required API keys (e.g., OpenAI) configured in your `.env` file before running the cells.
