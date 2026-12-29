# 🛡️ MCP Security with Permissions and Elicitation

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastMCP](https://img.shields.io/badge/FastMCP-2.12.5-blue?style=for-the-badge)
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?style=for-the-badge&logo=gradio&logoColor=white)
![Security](https://img.shields.io/badge/Focus-AI%20Security-green?style=for-the-badge)
![MCP](https://img.shields.io/badge/Protocol-MCP-purple?style=for-the-badge)

## 📌 Overview

This project demonstrates a security-focused Model Context Protocol (MCP)
architecture that controls how AI agents interact with external tools
and filesystem resources.

The system integrates permission-based access control, human-in-the-loop
approval, risk classification, and audit logging to manage AI-driven
operations.

It provides both a graphical MCP client and an AI-powered conversational
host for interacting with MCP tools.

## 🎯 Objectives

- Implement permission-based MCP tool execution.
- Prevent unauthorized tool operations.
- Introduce human approval for sensitive actions.
- Classify tools according to operational risk.
- Maintain an audit trail of permission decisions.
- Enable natural language interaction with MCP tools.
- Demonstrate user elicitation and confirmation workflows.

## 🏗️ System Architecture

![System Architecture](assets/system_architecture.png)

### Architecture Components

| Component | Responsibility |
|-----------|----------------|
| User Interface | Provides graphical and conversational interaction |
| AI Host | Interprets natural language requests |
| MCP Client | Manages communication with the MCP server |
| Permission Manager | Evaluates tool execution policies |
| Risk Assessment | Classifies tools according to risk |
| Approval Handler | Requests user authorization |
| MCP Server | Executes authorized tool operations |
| Audit Logger | Records tool decisions and execution events |
| File System | Stores and retrieves application data |

## 🚀 Key Features

### 1. Permission-Based Access Control

The application supports three permission policies.

| Policy | Behaviour |
|--------|-----------|
| 🟢 ALLOW | Executes the tool automatically |
| 🟡 ASK | Requires explicit user approval |
| 🔴 DENY | Blocks tool execution |

### 2. Risk-Based Tool Classification

| Tool | Risk Level | Permission |
|------|------------|------------|
| read_file | 🟢 Low | ALLOW |
| write_file | 🟡 Medium | ASK |
| delete_file | 🔴 High | DENY |
| execute_command | 🔴 Critical | DENY |

### 3. Human-in-the-Loop Approval

Sensitive operations require user authorization before execution.

The approval workflow allows users to review tool names, arguments,
and intended operations before granting permission.

### 4. AI-Powered MCP Host

The AI host enables natural language interaction with MCP tools.

Example requests include reading files, creating documents, and
requesting filesystem operations.

Tool execution remains subject to configured permission policies.

### 5. Audit Logging

The system records permission decisions and execution events with
timestamps to support monitoring and traceability.

### 6. User Elicitation

The project explores interactive confirmation workflows in which
additional user input may be requested before proceeding with an
operation.

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Application development |
| FastMCP | MCP server and client implementation |
| MCP SDK | Protocol communication |
| Gradio | Graphical user interface |
| LLM | Natural language understanding |
| JSON | Permission configuration and tool arguments |
| AsyncIO | Asynchronous communication |
| STDIO | Local client-server communication |
| Skills Network Labs | Development and testing environment |

## 📂 Recommended Project Structure

```text
MCP-Security-Permissions-and-Elicitation/
│
├── assets/
│   ├── system_architecture.png
│   ├── permission_client.png
│   ├── allow_policy.png
│   ├── deny_policy.png
│   ├── ask_policy.png
│   ├── approval_success.png
│   ├── ai_host.png
│   ├── ai_file_verification.png
│   └── audit_logs.png
│
├── data/
│   └── test.txt
│
├── mcp_permission_server.py
├── mcp_permission_client.py
├── mcp_permission_client_app.py
├── mcp_permission_host_app.py
├── permissions.json
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Step 1 — Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/MCP-Security-Permissions-and-Elicitation.git

cd MCP-Security-Permissions-and-Elicitation
```

### Step 2 — Create a Virtual Environment

```bash
python -m venv mcp_security_env
```

### Step 3 — Activate the Virtual Environment

Linux and macOS

```bash
source mcp_security_env/bin/activate
```

Windows

```bash
mcp_security_env\Scripts\activate
```

### Step 4 — Install Dependencies

```bash
python -m pip install -r requirements.txt
```

Configure the AI provider credentials required by the host application
before launching it outside the original lab environment.

### Step 5 — Launch the MCP Permission Client

```bash
python mcp_permission_client_app.py
```

### Step 6 — Launch the AI Host

Open another terminal, activate the virtual environment, and run:

```bash
python mcp_permission_host_app.py
```

Open the Gradio URLs displayed in the terminal.

## 🧪 Testing and Validation

### Test 1 — Allow Policy

**Tool:** `read_file`

```json
{
    "filepath": "test.txt"
}
```

**Expected Output**

```text
Sample content for testing
```

The configured policy permits automatic file reading.

![Allow Policy](assets/allow_policy.png)

---

### Test 2 — Deny Policy

**Tool:** `delete_file`

```json
{
    "filepath": "test.txt"
}
```

**Expected Output**

```text
Permission denied for tool: delete_file
```

The permission manager blocks the operation before execution.

![Deny Policy](assets/deny_policy.png)

---

### Test 3 — Ask Policy

**Tool:** `write_file`

```json
{
    "filepath": "new_file.txt",
    "content": "Test content"
}
```

**Expected Output Before Approval**

```text
Permission required for tool: write_file
```

![Approval Request](assets/ask_policy.png)

After selecting **Approve & Execute**, the operation completes.

**Observed Output**

```text
Successfully wrote to new_file.txt
```

![Approval Success](assets/approval_success.png)

## 🤖 AI Host Demonstration

![AI Host](assets/ai_host.png)

### Natural Language File Reading

**User Request**

```text
Read the contents of test.txt and display them.
```

**AI Response**

```text
Sample content for testing
```

### Controlled File Creation

**User Request**

```text
Create a new file named ai_security_demo.txt containing
"MCP Security Testing Successful".
```

The AI host requested confirmation and indicated that GUI authorization
was required.

The corresponding write operation was submitted separately through
the MCP Permission Client and approved using the graphical interface.

### File Verification

**User Request**

```text
Read ai_security_demo.txt and display its contents.
```

**AI Response**

```text
MCP Security Testing Successful
```

![AI File Verification](assets/ai_file_verification.png)

## 📊 Audit Logging

The audit log provides a chronological record of permission decisions
and filesystem operations.

![Audit Logs](assets/audit_logs.png)

### Sample Audit Events

```text
TOOL: read_file   - Decision: ALLOWED - Reason: Policy: allow
TOOL: delete_file - Decision: DENIED  - Reason: Policy: deny
TOOL: write_file  - Decision: ASK     - Reason: Awaiting approval
TOOL: write_file  - Decision: ALLOWED - Reason: Policy: ask
WRITE: ai_security_demo.txt
TOOL: read_file   - Decision: ALLOWED - Reason: Policy: allow
```

## ✅ Test Results

| Test Scenario | Expected Behaviour | Status |
|---------------|--------------------|--------|
| File Reading | Automatic execution | ✅ Passed |
| File Deletion in GUI | Execution blocked | ✅ Passed |
| File Writing | Approval required | ✅ Passed |
| Approved File Creation | Successful execution | ✅ Passed |
| AI File Reading | Correct content retrieval | ✅ Passed |
| AI Deletion Cancellation | Request cancelled | ✅ Passed |
| Audit Logging | Decisions recorded | ✅ Passed |
| Command Execution | Blocked by policy | Configured, untested |

## 🔐 Security Principles

- Least Privilege
- Permission-Based Access Control
- Human-in-the-Loop Authorization
- Risk-Based Decision Making
- Explicit User Confirmation
- Auditability and Traceability
- Restricted Tool Execution

## 💡 Real-World Applications

- Enterprise AI assistants
- AI-powered filesystem management
- Secure automation platforms
- Human-supervised AI agents
- Developer productivity assistants
- Governance and compliance monitoring

## 🔮 Future Enhancements

- Role-Based Access Control (RBAC)
- OAuth 2.0 authentication
- Persistent database-backed audit logging
- Real-time security monitoring dashboard
- Centralized permission management
- Multi-server MCP integration
- Automated anomaly detection
- Docker-based deployment
- Structured elicitation validation
- Shared approval management across AI and GUI clients

## 📚 Learning Outcomes

- Understanding MCP architecture and communication.
- Developing permission-aware MCP clients.
- Integrating LLMs with external tools.
- Implementing interactive approval workflows.
- Applying security principles to AI agents.
- Monitoring AI-driven operations through audit logs.

## 📖 Acknowledgements

Developed as part of the MCP Security with Permissions and Elicitation
lab using IBM Skills Network Labs and Coursera.

## 👩‍💻 Author

**Anuksha K**

M.Tech — Data Science

Areas of Interest: Artificial Intelligence, Generative AI, Agentic AI,
Machine Learning and AI Security.
