# Agents & Tool Calling: How LLMs Become Action-Takers

> **TL;DR:** Tool calling is how LLMs break free from text-only responses. Agents use tool calling to decide which action to take next, building multi-step workflows automatically. Without this, LLMs just respond textually. With this, LLMs become problem solvers.

---

# The Problem: LLMs Can't Act

### Before Tool Calling

```
User: "What's the weather in NYC? Also, book me a flight."

Response: "I can't actually check weather or book flights.
I can only tell you what I know from training data.
For weather, visit weather.com
For flights, visit kayak.com"

Problem: LLM is blocked at the knowledge cutoff date
├─ Can't access real-time weather
├─ Can't interact with airline systems
├─ Can't perform actions
└─ Stuck giving directions instead of solutions
```

### After Tool Calling

```
User: "What's the weather in NYC? Also, book me a flight."

LLM thinks:
├─ Step 1: Need weather data → Use weather_api tool
├─ Step 2: Need available flights → Use flight_api tool
├─ Step 3: Need to book → Use booking_tool

System executes:
├─ Calls weather_api("NYC") → Returns "72°F, sunny"
├─ Calls flight_api("NYC to LA", "tomorrow") → Returns options
├─ Calls booking_tool(flight_id=123) → Books flight

Response: "Weather in NYC is 72°F and sunny.
I've booked United flight 456 departing 2pm,
arriving 5pm. Total: $280."

Result: LLM solved the full problem with multiple tools
```

---

# How Tool Calling Works: Step-by-Step

## Phase 1: Planning

```
┌─────────────────────────────────────┐
│ User Input                          │
│ "What's my portfolio value?"        │
└────────────┬────────────────────────┘
             │
┌────────────▼────────────────────────┐
│ LLM Receives:                       │ 
│ 1. User question                    │
│ 2. Available tools description      │
│    ├─ get_portfolio_balance()       │
│    ├─ get_stock_price()             │
│    └─ calculate_returns()           │
│ 3. System prompt                    │
└────────────┬────────────────────────┘
             │
┌────────────▼────────────────────────┐
│ LLM Thinks:                         │
│ "I need to:                         │
│ 1. Get portfolio holdings           │
│ 2. Get current prices               │
│ 3. Calculate total value"           │
└────────────┬────────────────────────┘
```

## Phase 2: Tool Selection

```
┌────────────────────────────────────┐
│ LLM Outputs Tool Call               │
│ (Special JSON format)               │
├────────────────────────────────────┤
│ {                                   │
│   "tool": "get_portfolio_balance",  │
│   "args": {                         │
│     "account_id": "ACC123"          │
│   }                                 │
│ }                                   │
└────────────┬──────────────────────┘
             │
┌────────────▼───────────────────────┐
│ System Parses Output                │
│ Extracts: tool="get_portfolio..."   │
│ Extracts: args={"account_id": ...}  │
└────────────┬───────────────────────┘
```

## Phase 3: Execution

```
┌────────────────────────────────────┐
│ Execute Tool                        │
│ get_portfolio_balance(account_id)   │
└────────────┬───────────────────────┘
             │
┌────────────▼───────────────────────┐
│ Tool Returns Result                 │
│ {                                   │
│   "holdings": [                     │
│     {"symbol": "AAPL", "shares": 10}│
│     {"symbol": "MSFT", "shares": 5} │
│   ]                                 │
│ }                                   │
└────────────┬───────────────────────┘
```

## Phase 4: Continuation

```
┌────────────────────────────────────┐
│ LLM Receives Tool Result             │
│ "Now I have holdings, need prices"  │
└────────────┬───────────────────────┘
             │
┌────────────▼───────────────────────┐
│ LLM Calls Next Tool                 │
│ get_stock_price("AAPL")             │
│ get_stock_price("MSFT")             │
└────────────┬───────────────────────┘
             │
┌────────────▼───────────────────────┐
│ Results Returned                    │
│ AAPL: $190, MSFT: $380              │
└────────────┬───────────────────────┘
             │
┌────────────▼───────────────────────┐
│ LLM Calculates                      │
│ AAPL value: 10 × $190 = $1,900      │
│ MSFT value: 5 × $380 = $1,900       │
│ Total: $3,800                       │
└────────────┬───────────────────────┘
             │
┌────────────▼───────────────────────┐
│ LLM Outputs Final Response          │
│ "Your portfolio is worth $3,800"    │
└────────────────────────────────────┘
```

---

# Tool Calling vs Function Calling

### Are They The Same?

```
Term Usage:
├─ OpenAI: "Function Calling"
├─ Anthropic: "Tool Use"
├─ Open-source: Both terms used
└─ Same concept, different names

Core mechanism:
├─ LLM outputs structured instruction
├─ Parser extracts what tool & parameters
├─ System executes tool
├─ Results fed back to LLM
└─ LLM continues reasoning
```

### Format Differences

```
OpenAI Format (JsonSchema):
┌────────────────────────────┐
│ {                          │
│   "type": "function",      │
│   "function": {            │
│     "name": "get_weather", │
│     "description": "...",  │
│     "parameters": {...}    │
│   }                        │
│ }                          │
└────────────────────────────┘

Anthropic Format (Tool Use):
┌────────────────────────────┐
│ {                          │
│   "type": "tool_use",      │
│   "id": "tool_123",        │
│   "name": "get_weather",   │
│   "input": {...}           │
│ }                          │
└────────────────────────────┘

Both achieve same result:
└─ Structured LLM output → Tool execution
```

---

# Real Example: Multi-Tool Agent

### Scenario: "Show me sales for Q4 broken down by region"

```
Step 1: User Query
────────────────────────────────────
"Show me sales for Q4 broken down by region"

Step 2: LLM Analysis
────────────────────────────────────
LLM thinks: "Need to:
1. Define Q4 (Oct-Dec 2024)
2. Query database for sales data
3. Aggregate by region
4. Format results"

Step 3: Tool Call #1
────────────────────────────────────
Tool: query_sales_data
Args: {
  "start_date": "2024-10-01",
  "end_date": "2024-12-31",
  "group_by": "region"
}

Result:
{
  "regions": {
    "North": [
      {"date": "2024-10-01", "amount": 15000},
      {"date": "2024-10-02", "amount": 18000},
      ...
    ],
    "South": [...],
    "East": [...],
    "West": [...]
  }
}

Step 4: LLM Processing
────────────────────────────────────
LLM receives data, realizes:
"I should also show visualizations"

Step 5: Tool Call #2
────────────────────────────────────
Tool: create_chart
Args: {
  "data": {...},
  "type": "bar_chart",
  "x_axis": "region",
  "y_axis": "total_sales"
}

Result: Chart image URL

Step 6: Final Response
────────────────────────────────────
"Q4 Sales by Region:
- North: $1.2M (35%)
- South: $0.8M (24%)
- East: $0.6M (18%)
- West: $0.7M (23%)

[Chart image]

North region led performance,
up 15% from Q3."
```

---

# Tool Design Best Practices

### 1. Tool Description (Critical!)

```
BAD Description:
└─ "search" - Searches for stuff

GOOD Description:
├─ "search_weather_api"
├─ Description: "Get current weather for a location"
├─ Parameters:
│  ├─ location: Required. City name, e.g., 'New York'
│  ├─ units: Optional. 'celsius' or 'fahrenheit'
│  └─ include_forecast: Optional. True to get 7-day forecast
├─ Returns: Current temp, conditions, humidity
└─ Example: search_weather("London", units="celsius")

Why specific descriptions matter:
├─ LLM understands when to use tool
├─ Fewer incorrect tool calls
├─ Fewer hallucinated arguments
└─ 40-50% improvement in accuracy
```

### 2. Argument Validation

```
Tool Definition:
┌──────────────────────────────────┐
│ def transfer_money(               │
│   from_account: str,  # Required   │
│   to_account: str,    # Required   │
│   amount: float       # Required   │
│ ) -> TransferResult:              │
│   # Validate inputs               │
│   if not valid_account(from_account):
│     raise InvalidAccount(...)     │
│   if amount <= 0:                 │
│     raise InvalidAmount(...)      │
│   # Execute                       │
│   return execute_transfer(...)    │
└──────────────────────────────────┘

Why validation important:
├─ LLM might pass invalid arguments
├─ Tool should reject clearly
├─ Gives LLM chance to retry
└─ Prevents bad actions (money loss!)
```

### 3. Clear Return Format

```
UNCLEAR:
└─ return True  # What does True mean?

CLEAR:
├─ return {
│   "success": True,
│   "transaction_id": "TXN123",
│   "amount_transferred": 1000,
│   "from_balance": 5000,
│   "to_balance": 6000,
│   "timestamp": "2024-03-04T10:30:00Z"
│ }

Why structured returns:
├─ LLM understands what happened
├─ Can reference in response
├─ Easy to chain with other tools
└─ Better error handling
```

---

# Common Tool Calling Patterns

### Pattern 1: Sequential Tools

```
Q: "Email me a report on Q4 sales"

Flow:
┌─ Step 1: Query database ("Get sales data")
├─ Step 2: Generate report ("Create PDF")
└─ Step 3: Send email ("Email report")

Code:
def execute_task():
    data = query_sales_db(q4=True)
    report = generate_pdf_report(data)
    send_email("user@example.com", report)
    return "Report sent!"
```

### Pattern 2: Parallel Tools

```
Q: "Compare weather in 5 cities"

Flow:
├─ Call weather("NYC")      ─┐
├─ Call weather("LA")        ├─ All in parallel
├─ Call weather("Chicago")   │
├─ Call weather("Boston")    │
└─ Call weather("Seattle")  ─┘

Then:
└─ Synthesize results into comparison

Code:
async def execute_task():
    results = await asyncio.gather(
        weather("NYC"),
        weather("LA"),
        weather("Chicago"),
        weather("Boston"),
        weather("Seattle")
    )
    return synthesize_comparison(results)
```

### Pattern 3: Conditional Tools

```
Q: "Is my portfolio healthy?"

Flow:
┌─ Step 1: Get portfolio value
├─ Step 2: Analyze allocation
│   ├─ IF stocks < 30% → suggest rebalance
│   ├─ IF bonds > 60% → suggest more risk
│   └─ IF else → healthy
│
└─ Step 3: If rebalance needed, suggest tools
    ├─ Tool: suggest_rebalancing()
    └─ Tool: estimate_tax_impact()

Decision tree:
```

### Pattern 4: Error Recovery

```
Scenario: Tool fails

Flow:
┌─ Try tool_a() → FAILS
│  └─ LLM decides: retry or alternate?
├─ Retry tool_a() with different args → SUCCEEDS
│  └─ Continue
└─ If still fails: Use fallback tool_b()

Example:
Step 1: Try "get_real_time_price("AAPL")"
        → API down, ERROR

Step 2: LLM thinks "API down, use cached price"
        → Call "get_cached_price("AAPL")"
        → Returns older price ($185)

Step 3: Return to user with caveat:
        "Last price: $185 (as of 2 hours ago)"
```

---

# Production Considerations

### Token Cost Optimization

```
Problem: Tool calling adds tokens
├─ Tool descriptions add tokens
├─ Format specifications add tokens
├─ Results add tokens
└─ Cost: 2-5x more tokens per request

Solution strategies:
├─ Strategy 1: Compress tool descriptions
│  └─ Before: Full 500-char description
│  └─ After: 50-char concise version
│  └─ Savings: 30% token reduction

├─ Strategy 2: Tool batching
│  └─ Only show relevant tools
│  └─ For Q&A: Hide payment tools
│  └─ Savings: 40% token reduction

├─ Strategy 3: Smaller models
│  └─ Use GPT-3.5 for simple tool calling
│  └─ Use GPT-4 only for complex logic
│  └─ Savings: 70% cost reduction

├─ Strategy 4: Caching
│  └─ Cache tool descriptions
│  └─ Reuse across requests
│  └─ Savings: 50% token reduction
```

### Safety & Guardrails

```
Tool Calling Safety:

┌─ Level 1: Input Validation
│  ├─ Check arguments are valid types
│  ├─ Check ranges (e.g., amount > 0)
│  └─ Reject suspicious patterns
│
├─ Level 2: Permission Checks
│  ├─ User can access this resource?
│  ├─ Tool matches user role?
│  └─ Audit trail for sensitive ops
│
├─ Level 3: Rate Limiting
│  ├─ Max 10 tool calls per request
│  ├─ Timeout after 30 seconds
│  └─ Prevent infinite loops
│
└─ Level 4: Dry Run
   ├─ Show user what will execute
   ├─ Require confirmation for sensitive ops
   └─ "Transfer $10,000? [Confirm]"
```

### Monitoring & Debugging

```
What to log:
├─ Tool name called
├─ Arguments passed
├─ Execution time
├─ Success/failure
├─ Result summary (first 100 chars)
└─ LLM reasoning (if available)

Example log entry:
{
  "timestamp": "2024-03-04T10:30:00Z",
  "request_id": "REQ123",
  "tools_used": ["get_portfolio", "get_prices"],
  "latency_ms": 450,
  "status": "success",
  "user_id": "USER456"
}

Alerting:
├─ If tool fails > 3x → investigate
├─ If latency > 5s → optimize
├─ If cost > budget → scale back
└─ If errors spike → rollback
```

---

# Tool Calling Frameworks

### OpenAI Function Calling

```python
from openai import OpenAI

client = OpenAI()

tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "Get weather for a location",
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string",
                        "description": "City name"
                    }
                },
                "required": ["location"]
            }
        }
    }
]

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{
        "role": "user",
        "content": "What's the weather in NYC?"
    }],
    tools=tools
)

# Process response
if response.choices[0].message.tool_calls:
    tool_call = response.choices[0].message.tool_calls[0]
    print(f"Tool: {tool_call.function.name}")
    print(f"Args: {tool_call.function.arguments}")
```

### Anthropic Tool Use

```python
import anthropic
import json

client = anthropic.Anthropic()

tools = [
    {
        "name": "get_weather",
        "description": "Get weather for a location",
        "input_schema": {
            "type": "object",
            "properties": {
                "location": {
                    "type": "string",
                    "description": "City name"
                }
            },
            "required": ["location"]
        }
    }
]

response = client.messages.create(
    model="claude-3-5-sonnet",
    max_tokens=1024,
    tools=tools,
    messages=[{
        "role": "user",
        "content": "What's the weather in NYC?"
    }]
)

# Process response
for block in response.content:
    if block.type == "tool_use":
        print(f"Tool: {block.name}")
        print(f"Args: {block.input}")
```

---

# Comparison: With vs Without Tool Calling

| Aspect | Without Tool Calling | With Tool Calling |
|--------|----------------------|------------------|
| **Capability** | Text-only responses | Actions + text |
| **Real-time data** | ❌ Knowledge cutoff | ✅ Real-time API calls |
| **Workflows** | Manual multi-step | Automatic multi-step |
| **Precision** | General answers | Specific, accurate answers |
| **Actions** | None (just talk) | Execute, modify, create |
| **Complexity** | Linear (Q→A) | Agentic loops |
| **Dev time** | 1 week simple | 1-2 weeks with tools |
| **Cost** | Low | Medium (more tokens) |
| **Examples** | ChatGPT | ChatGPT with plugins, Code interpreter |

---

# Real-World Success Stories

### Case Study 1: Customer Service Bot

```
Before Tool Calling:
├─ Bot answers FAQ only
├─ Cannot access customer account
├─ Cannot process refunds
└─ Result: 80% of issues need human

After Tool Calling:
├─ Bot accesses customer history
├─ Bot looks up order details
├─ Bot initiates refund (with approval)
├─ Bot provides personalized help
└─ Result: 95% resolved automatically

Performance: 50 FTE → 3 FTE for Tier 1 support
```

### Case Study 2: Data Analytics Assistant

```
Before Tool Calling:
├─ Analyst manually writes SQL queries
├─ Analyst chases data from different sources
├─ Analyst creates charts manually
└─ Time per question: 30 minutes

After Tool Calling:
├─ User asks in English: "TOP 5 products by revenue"
├─ Tool creates query automatically
├─ Tool executes query on data warehouse
├─ Tool generates chart
├─ Tool presents insights
└─ Time per question: 10 seconds

Speed improvement: 180x faster
```

---

**Written by:** Md Parwez (Next-Token Lab)  
**Enhanced with:** Complete tool calling architecture, design patterns, production strategies  
**Last updated:** March 4, 2026
