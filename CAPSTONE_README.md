# Multi-Agent AI System for IT Support

## Project Overview

This capstone project demonstrates a multi-agent AI system for IT support using LangGraph and Google Gemini. The system receives an IT support request, classifies the request, and routes it to the appropriate specialized agent.

The system uses a stateful LangGraph workflow:

User → Intake Agent → Knowledge Agent / Workflow Agent / Escalation Agent

## Agents

### 1. Intake Agent
The Intake Agent analyzes the user's request and classifies it as KNOWLEDGE, WORKFLOW, or ESCALATE.

### 2. Knowledge Agent
The Knowledge Agent searches the IT knowledge base for relevant information. Role-Based Access Control (RBAC) ensures users only receive information they are authorized to access.

### 3. Workflow Agent
The Workflow Agent handles action-based requests. In this prototype, it simulates an SSO account reset and creates a mock Jira audit ticket.

### 4. Escalation Agent
The Escalation Agent handles requests requiring human IT support and creates a high-priority mock Jira ticket.

## Technologies Used

- Python
- LangGraph
- LangChain
- Google Gemini 2.5 Flash
- Google Colab
- Role-Based Access Control (RBAC)
- Mock MCP Tools
- GitHub

## Security

The system uses RBAC to protect restricted IT information. For example, when a student requests admin-only SSH information, the system does not reveal the restricted information and instead escalates the request to human IT support.

## Test Results

| Test | Request | Route | Result |
|---|---|---|---|
| 1 | Eduroam Wi-Fi setup | KNOWLEDGE | Passed |
| 2 | SSO account reset | WORKFLOW | Passed |
| 3 | Restricted SSH information | ESCALATE | Passed |

All three test scenarios were routed successfully.

## Architecture

User  
↓  
Intake Agent  
↓  
Knowledge Agent / Workflow Agent / Escalation Agent  
↓  
KB + RBAC / MCP Tools / Human Support

## Conclusion

This project demonstrates how a multi-agent architecture can improve IT support by assigning different responsibilities to specialized agents. LangGraph manages routing and shared state, Gemini provides AI reasoning, RBAC protects restricted information, and mock MCP tools demonstrate how the system could interact with enterprise IT services.
