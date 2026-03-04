--
# MCP Deep Dive

## Building Production Tool-Enabled AI Systems

In the early days of LLM applications, connecting models to tools was chaotic.

Every framework implemented tool calling differently.

Developers wrote glue code like this:

```text
LLM → detect intent
     → parse tool name
     → call function
     → inject result into prompt
     → ask model again
```

It worked.

But it wasn’t scalable.

Every system implemented its own format for:

* tool definitions
* invocation logic
* result formatting
* error handling

There was **no universal protocol**.

Then came **MCP — Model Context Protocol**.

---

# What MCP Actually Is

MCP is a **standardized protocol that connects AI models to external tools and data systems.**

Think of it as:

```text
HTTP → communication between services

MCP → communication between LLMs and tools
```

Instead of frameworks inventing their own formats, MCP defines a **universal contract**.

---

# Why MCP Exists

Before MCP, tool integrations looked like this:

```text
LangChain
 ├ tool schema A
 ├ tool invocation format A
 └ context format A

LlamaIndex
 ├ tool schema B
 ├ tool invocation format B
 └ context format B

AutoGen
 ├ tool schema C
 ├ tool invocation format C
 └ context format C
```

Each framework was incompatible.

Developers had to rewrite tool integrations again and again.

MCP solves this by defining a **shared protocol layer**.

---

# MCP System Architecture

![Image](https://portkey.ai/blog/content/images/2024/12/whatismcp.png)

![Image](https://www.descope.com/_next/image?q=75\&url=https%3A%2F%2Fimages.ctfassets.net%2Fxqb1f63q68s1%2F6R2RtSw84mTFLKfYBPpqNQ%2Ff1ef779c252dde2997f6cc1ab92fa794%2FMCP_general_architecture-min.png\&w=1920)

![Image](https://docs.litellm.ai/assets/ideal-img/mcp_2.f6e45ec.1920.png)

![Image](https://miro.medium.com/0%2AgUhUnH3rBBCoDEje.gif)

The MCP system typically includes four major components:

```text
User
 ↓
Client Application
 ↓
LLM
 ↓
MCP Client Bridge
 ↓
MCP Server (tools)
 ↓
Tool Result
 ↓
LLM Response
```

The protocol manages all interactions between the LLM and external capabilities.

---

# The MCP Interaction Flow

Let’s walk through a real request.

User asks:

```text
"What's the weather in New York?"
```

Step-by-step system behavior:

```text
1. User query arrives
2. Client sends query to LLM
3. LLM decides tool is required
4. LLM generates tool call
5. MCP client validates request
6. MCP server executes tool
7. Result returned to LLM
8. LLM generates final answer
```

This loop may happen multiple times.

---

# Core MCP Components

MCP systems are built from three main building blocks.

---

# 1️⃣ MCP Client

The MCP client lives in the application layer.

It manages:

* conversation state
* tool routing
* execution flow
* context injection

Simplified example:

```python
class MCPClient:

    def process_user_input(self, message):

        response = llm.chat(
            messages=self.context,
            tools=self.get_tools()
        )

        if response.has_tool_call():

            tool = response.tool_call.name
            params = response.tool_call.parameters

            result = self.execute_tool(tool, params)

            self.context.append(result)

            response = llm.chat(self.context)

        return response.text
```

The client orchestrates the entire loop.

---

# 2️⃣ MCP Protocol (Message Format)

MCP uses **JSON-RPC 2.0** style messages.

Example initialization request:

```json
{
 "jsonrpc": "2.0",
 "method": "initialize",
 "params": {
   "protocolVersion": "2024-11-05",
   "capabilities": {
     "tools": true
   }
 }
}
```

The server responds with available tools.

Example:

```json
{
 "tools": [
   {
     "name": "web_search",
     "description": "Search the web",
     "inputSchema": {
       "type": "object",
       "properties": {
         "query": { "type": "string" }
       }
     }
   }
 ]
}
```

Once discovered, tools can be invoked.

---

# 3️⃣ MCP Server

The MCP server provides actual capabilities.

Examples include:

```text
Web search
Database queries
GitHub access
Weather APIs
Filesystem access
```

Example server:

```python
class WebSearchServer:

    def get_tools(self):

        return {
            "web_search": {
                "description": "Search the web",
                "schema": {
                    "query": "string"
                }
            }
        }

    def call_tool(self, tool, params):

        if tool == "web_search":

            results = search_engine.search(
                params["query"]
            )

            return results
```

Servers expose tools to the ecosystem.

---

# Tool Execution Lifecycle

When a tool call happens, MCP follows a strict process.

```text
1 Validate tool schema
2 Check parameters
3 Route request to server
4 Execute tool
5 Handle timeout/errors
6 Format result
7 Return to LLM
```

Error handling is standardized.

Example errors:

```text
Tool not found
Invalid parameters
Timeout
Server unavailable
Malformed result
```

This makes systems far more reliable.

---

# Multi-Tool Workflows

One of MCP’s biggest strengths is chaining tools.

Example query:

```text
"What restaurants in NYC have 5-star ratings today?"
```

Execution chain:

```text
1 Call weather tool
2 Call restaurant search
3 Call restaurant details API
4 Combine results
5 Generate answer
```

This creates **multi-step reasoning workflows**.

---

# Example MCP Workflow

Imagine a developer assistant.

Connected MCP servers:

```text
GitHub Server
 ├ list_repos
 ├ get_issue
 ├ create_pull_request

Code Server
 ├ read_file
 ├ list_directory
 ├ get_git_diff
```

User request:

```text
"Create a PR fixing issue #123"
```

Execution sequence:

```text
get_issue_details
search_code
read_file
create_pull_request
comment_on_issue
```

The LLM orchestrates the entire workflow through MCP.

---

# Building a Simple MCP Tool Server

Example calculator server:

```python
from mcp.server import Server

class CalculatorServer(Server):

    def register_tools(self):

        self.register_tool(
            name="add",
            schema={
                "a": "number",
                "b": "number"
            },
            handler=self.add
        )

    def add(self, a, b):
        return a + b
```

Once running, the LLM can automatically call:

```text
add(4, 5)
```

and use the result in reasoning.

---

# MCP vs Traditional Tool Calling

| Feature         | Raw APIs | Function Calling | MCP    |
| --------------- | -------- | ---------------- | ------ |
| Standardization | ❌        | partial          | ✅      |
| Multi-server    | ❌        | difficult        | ✅      |
| Error handling  | manual   | basic            | robust |
| Extensibility   | low      | medium           | high   |
| Debugging       | hard     | medium           | easy   |

MCP provides a **clean separation between models and tools**.

---

# Security Considerations

Tool access must be controlled.

Example protections:

```text
Server-side authorization
Rate limiting
Tool whitelisting
Human approval workflows
```

Example rule:

```text
delete_file tool
→ requires admin confirmation
```

Sensitive data should be masked before returning to the LLM.

---

# Real-World MCP Applications

Production MCP systems are already used for:

```text
Developer assistants
Data analysis pipelines
Customer support agents
Automation workflows
Internal copilots
```

These systems integrate dozens of tools.

---

# Best Video to Understand MCP

**Model Context Protocol Explained (Visual Walkthrough)**

[https://www.youtube.com/watch?v=Z8jC1l9iL8U](https://www.youtube.com/watch?v=Z8jC1l9iL8U)

This explains MCP architecture and tool workflows visually.

---

# The Big Idea Behind MCP

The key insight behind MCP is simple:

```text
LLMs should not directly execute actions.
```

Instead they should:

```text
Reason
↓
Call tools
↓
Read results
↓
Reason again
```

This creates **safe, structured, and extensible AI systems**.

---

# Final Engineering Insight

Without MCP:

```text
LLM integrations become brittle.
```

With MCP:

```text
Tools become plug-and-play capabilities.
```

This transforms LLMs from **text generators** into **action-capable systems**.

---

# Closing Thought

The future of AI systems will not be just models.

It will be **models + tools + protocols**.

And MCP is becoming the **standard language that connects them all**.

---

**— By Md Parwez (written by me and enhanced by gpt) | Next-Token Lab**
