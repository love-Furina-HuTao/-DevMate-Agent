# DevMate Agent

An intelligent developer assistant powered by **MiMo API** with an agent-like reasoning workflow.

> This is **not** just a chatbot. It analyzes your request, classifies the task, routes it to the appropriate handler, and generates structured, actionable responses.

---

## 🧠 Agent Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌─────────────┐     ┌──────────────┐
│  User Input   │ ──► │ Task Analyzer│ ──► │ Intent Router│ ──► │ MiMo API    │ ──► │ Formatted    │
│               │     │ (Pattern +   │     │ (Selects     │     │ (LLM Call)  │     │ Response     │
│               │     │  Confidence) │     │  Handler)    │     │             │     │ + Metadata   │
└──────────────┘     └──────────────┘     └──────────────┘     └─────────────┘     └──────────────┘
```

### Workflow Steps

1. **Parse Request** — Receive and validate user input
2. **Analyze Intent** — Pattern-based classification with confidence scoring
   - `code` → Code generation
   - `bug` → Bug fixing
   - `explain` → Concept explanation
   - `general` → General conversation
3. **Route to Handler** — Select appropriate system prompt based on intent
4. **Build Context** — Retrieve conversation history for multi-turn memory
5. **Call Model** — Send structured messages to MiMo v2.5 API
6. **Format Output** — Return response with workflow metadata (steps, intent, confidence)

### Module Structure

```
server/
 ├── index.js        → Express server, REST API routes
 ├── agent.js        → Agent workflow engine (core pipeline)
 ├── analyzer.js     → Task classification with pattern matching
 └── memory.js       → Sliding-window conversation memory

client/
 ├── index.html      → ChatGPT-style UI with thinking animation
 └── app.js          → Frontend logic, API calls, markdown rendering
```

---

## ⚡ Features

| Feature | Description |
|---------|-------------|
| **Task Analysis** | Pattern-based intent classification with confidence scoring |
| **Agent Workflow** | Step-by-step reasoning pipeline with visible thinking steps |
| **Code Generator** | Generates clean Python/JavaScript code with best practices |
| **Bug Fixer** | Analyzes error messages and provides root cause + fix |
| **Explanation Module** | Breaks down complex concepts with analogies and examples |
| **Multi-turn Memory** | Maintains conversation context with sliding window |
| **Chat UI** | ChatGPT-style interface with code highlighting |
| **Thinking Animation** | Shows real-time agent reasoning steps |

---

## 🚀 Setup

### Prerequisites

- Node.js 18+ (for native `fetch` support)
- A MiMo API key (get one at [mimo.chat](https://mimo.chat))

### Installation

```bash
# 1. Clone or copy the project
cd devmate-agent

# 2. Install dependencies
npm install

# 3. Configure API key
cp .env.example .env
# Edit .env and set your MIMO_API_KEY

# 4. Start the server
npm start
```

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `MIMO_API_KEY` | Your MiMo API key | (required) |
| `MIMO_MODEL` | Model to use | `mimo-v2.5` |
| `PORT` | Server port | `3000` |

---

## 💡 Example Usage

### Code Generation

```
Write a Python function that implements merge sort
```

→ Agent detects intent: `code` → Generates clean, commented merge sort implementation.

### Bug Fixing

```
TypeError: cannot read property 'map' of undefined
in React component: {data.items.map(...)}
```

→ Agent detects intent: `bug` → Explains root cause and provides fix with code.

### Concept Explanation

```
Explain how JavaScript closures work with examples
```

→ Agent detects intent: `explain` → Breaks down closures with analogies and code.

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/chat` | Send a message to the agent |
| `GET` | `/sessions` | List active conversation sessions |
| `DELETE` | `/sessions/:id` | Clear a conversation session |
| `GET` | `/health` | Server health check |

### POST /chat

```json
// Request
{
  "message": "Write a quick sort in Python",
  "sessionId": "optional-existing-session-id"
}

// Response
{
  "response": "```python\ndef quick_sort(arr):...",
  "analysis": {
    "intent": "code",
    "confidence": 0.85,
    "tags": ["code-generation", "python"]
  },
  "workflow": {
    "steps": [
      { "step": 1, "action": "parse_request", "status": "done" },
      { "step": 2, "action": "analyze_intent", "status": "done", "result": "code" },
      { "step": 3, "action": "route_to_handler", "status": "done", "handler": "code" },
      { "step": 4, "action": "call_model", "status": "done", "tokens": 245 },
      { "step": 5, "action": "format_output", "status": "done" }
    ]
  },
  "sessionId": "abc123..."
}
```

---

## 🏗️ Project Structure

```
devmate-agent/
 ├── server/
 │   ├── index.js       # Express server + API routes
 │   ├── agent.js       # Agent workflow engine
 │   ├── analyzer.js    # Task classification (pattern-based)
 │   └── memory.js      # Conversation memory (sliding window)
 │
 ├── client/
 │   ├── index.html     # Chat UI (dark theme, responsive)
 │   └── app.js         # Frontend logic + markdown rendering
 │
 ├── .env.example       # Environment variable template
 ├── package.json       # Dependencies + scripts
 └── README.md          # This file
```

---

## 🧪 Advanced Features

- **Thinking Animation**: The UI shows real-time agent reasoning steps with animated indicators
- **Intent Confidence**: Each response includes confidence score and detected tags
- **Workflow Transparency**: Full pipeline steps are returned in the API response
- **Session Persistence**: Conversations maintain context across multiple turns
- **Code Highlighting**: Syntax highlighting for code blocks in the UI

---

## 📄 License

MIT
