# 🤖 Agentic AI Group Chat with AutoGen

A multi-agent AI system built with Microsoft AutoGen that simulates a corporate group chat for gathering hiring requirements across departments — triggered by a real-world business scenario: a mobile gaming company pivoting to PS5 game development.

---

## 📌 Problem Statement

A mobile gaming company is launching a new game for **PS5**, requiring expertise beyond their current mobile-focused team. The **HR department** must determine hiring needs by collaborating with relevant internal departments.

This project implements an **agentic group chat system** where:
- HR initiates the discussion
- A **Group Chat Manager** orchestrates the conversation
- Department heads (Product, Engineering, Marketing, Customer Support) each respond with their hiring requirements

---

## 🧠 Architecture

```
HR Agent (Initiator)
       │
       ▼
Group Chat Manager
       │
  ┌────┼────┬────────────┐
  ▼    ▼    ▼            ▼
Product  Engineering  Marketing  Customer Support
 Agent     Agent       Agent         Agent
```

Each agent is a `ConversableAgent` powered by `gpt-4o-mini`, with a custom system prompt reflecting their departmental role and goals.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [AutoGen](https://github.com/microsoft/autogen) | Multi-agent orchestration framework |
| `ConversableAgent` | Individual department agent |
| `GroupChat` | Manages multi-agent conversation |
| `GroupChatManager` | Routes messages between agents |
| OpenAI `gpt-4o-mini` | Underlying LLM for all agents |

---

## 📂 Project Structure

```
agentic_ai_group_chat_autogen.ipynb   # Main notebook with all agent definitions and chat logic
README.md                              # Project documentation
```

---

## ⚙️ Setup & Usage

### 1. Install Dependencies

```bash
pip install autogen
```

### 2. Set Your OpenAI API Key

When prompted in the notebook:

```python
from getpass import getpass
OPENAI_API_KEY = getpass("Enter OpenAI API Key")
```

Or set it directly in your environment:

```bash
export OPENAI_API_KEY=your_key_here
```

### 3. Run the Notebook

Open `agentic_ai_group_chat_autogen.ipynb` in Jupyter and run all cells top to bottom.

---

## 🧩 Agents Overview

| Agent | Role | Responsibility |
|-------|------|----------------|
| `hr_agent` | HR Head | Initiates the conversation; gathers hiring requirements from all departments |
| `product_agent` | Product Head | Lists PM roles, skills, and budget for the PS5 game |
| `engineering_agent` | Engineering Head | Specifies technical hires — developers, QA, DevOps |
| `marketing_agent` | Marketing Head | Defines marketing team structure and required skill sets |
| `customer_support_agent` | Support Head | Outlines CS team requirements for the new product |

---

## 💬 Sample Initiating Message

```
"A gaming company focused on mobile games is launching a new game designed for PS5.
Provide hiring requirements for this new product."
```

The HR agent sends this message to the Group Chat Manager, which routes it to each department agent over **5 rounds** of conversation (`max_round=5`).

---

## 📤 Extracting Agent Responses

After the chat concludes, you can retrieve the last response from any specific agent:

```python
agent_name_to_find = "customer_support_agent"

for agent, interactions in group_chat_manager.chat_messages.items():
    filtered = [i for i in interactions if i.get('name') == agent_name_to_find]
    if filtered:
        print(filtered[-1]['content'])
```

---

## 📝 Key Concepts Demonstrated

- **Multi-agent group chat** with AutoGen's `GroupChat` + `GroupChatManager`
- **Automatic speaker selection** (`speaker_selection_method="auto"`) — the LLM decides who speaks next
- **Role-based system prompts** to simulate real department heads
- **Chat summarization** via `summary_method="last_msg"`
- **Filtering chat history** by agent name post-conversation

---

## 🚀 Potential Extensions

- Add a **Finance agent** for budget approvals
- Implement **human-in-the-loop** mode (`human_input_mode="ALWAYS"`) for HR
- Export the full hiring plan as a structured JSON or PDF report
- Swap `gpt-4o-mini` for other models (Claude, Gemini) via AutoGen's config list
- Add **sequential chats** for multi-stage planning (hiring → onboarding → training)

---

## 📄 License

This project is for educational and demonstration purposes. Feel free to fork and extend.
This project is for educational purposes. Feel free to use and adapt it for your own learning.
