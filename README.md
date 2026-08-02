# AI Observability Lab Environment: Arize Phoenix & OpenTelemetry

An advanced engineering sandbox designed to monitor, log, and audit Large Language Models (LLMs) and multi-turn autonomous agents. This repository establishes a secure, passive network logging telemetry pipeline to intercept application payloads, isolate multi-step tool calls, and surface API runtime failures.

## Architecture Blueprint

Your local application payload uses OpenTelemetry to bypass unencrypted network blocks by routing spans out of an isolated host container interface.

```text
┌─────────────────────────┐         OpenTelemetry OTLP         ┌─────────────────────────┐
│     Your Python Code     │ ────────────────────────────────> │    Docker Container     │
│  (Instrumented OpenAI)   │        (Port 6006 Pipeline)       │ (Arize Phoenix Engine)  │
└─────────────────────────┘                                    └─────────────────────────┘
                                                                            │
                                                                            ▼
                                                               ┌─────────────────────────┐
                                                               │  http://localhost:6006  │
                                                               │  (Interactive UI Tree)  │
                                                               └─────────────────────────┘
```

## Lab Visualizations

### 1. Telemetry Dashboard Summary
*Captures real-time token traffic, application execution delays, and underlying validation errors.*
![Phoenix Traces Overview](doc/assets/dashboard-overview.png)

### 2. Multi-Turn Agent Span Hierarchy
*Maps conversational logic loops, tool-calling evaluation pathways, and localized computation returns.*
![Span Tree](doc/assets/agent-span-tree.png)

### 3. Hidden Errors Capture
*Captures real-time hidden errors and API violations.*
![Error Trace](doc/assets/error-trace.png)

---

## Step-by-Step Lab Setup

### 1. Launch the Isolated Analytics Engine
Because local script runtimes tear down active background servers on script completion, the visualization portal is anchored inside Docker:
```bash
docker run -d -p 6006:6006 -p 4317:4317 --name phoenix-lab arizephoenix/phoenix:latest
```
*Access the empty live interface directly at `http://localhost:6006` or `http://127.0.0.1:6006`.*

### 2. Install Transmission Packages
Install the pre-compiled OpenTelemetry wrappers. This prevents database engine dependencies (`sqlean`) from breaking during host setup:
```bash
pip install openai openinference-instrumentation-openai opentelemetry-sdk opentelemetry-exporter-otlp
```

### 3. Run the Unified Lab Script (`send_data.py`)
This file implements four discrete trace categories: basic completions, tool schemas, round-trip tool feedback execution loops, and explicit failure monitoring.

```python
import os
import json
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from openinference.instrumentation.openai import OpenAIInstrumentor
import openai

# 1. API Configuration (Inject Restricted Scopes Only)
os.environ["OPENAI_API_KEY"] = "sk-proj-YOUR_KEY_HERE"

# 2. OpenTelemetry Network Pipeline Binding
provider = TracerProvider()
trace.set_tracer_provider(provider)
otlp_exporter = OTLPSpanExporter(endpoint="http://localhost:6006/v1/traces")
provider.add_span_processor(SimpleSpanProcessor(otlp_exporter))

# 3. Apply Passive Telemetry Wrapping
OpenAIInstrumentor().instrument()
client = openai.OpenAI()

# === PHASE A: Standard Text Logging ===
print(" Logging standard text completions...")
response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Hello Phoenix! Confirm connection pipeline."}]
)
print(f" Response: {response.choices[0].message.content}")

# === PHASE B: Multi-Turn Agent Tool-Choice Tracking ===
print("\n Tracking multi-turn agent tool-choice logic...")
tools = [{
    "type": "function",
    "function": {
        "name": "calculate_lab_metrics",
        "description": "Calculate total logs processed per second.",
        "parameters": {
            "type": "object",
            "properties": {
                "logs": {"type": "integer"},
                "seconds": {"type": "integer"}
            },
            "required": ["logs", "seconds"]
        }
    }
}]

agent_response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Calculate metrics for 5000 logs over 10 seconds."}],
    tools=tools,
    tool_choice="auto"
)

# === PHASE C: Round-Trip Tool Execution Closure ===
tool_calls = agent_response.choices[0].message.tool_calls
if tool_calls:
    call_id = tool_calls[0].id
    function_name = tool_calls[0].function.name
    function_args = json.loads(tool_calls[0].function.arguments)
    
    print(f" AI requested tool: {function_name} with args: {function_args}")
    
    # Execute native script tool calculation logic
    rate = function_args.get("logs") / function_args.get("seconds")
    tool_output = json.dumps({"status": "success", "processed_per_second": rate})
    
    print(" Pushing tool output back to agent loop for final deduction...")
    final_response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "user", "content": "Calculate metrics for 5000 logs over 10 seconds."},
            agent_response.choices[0].message,
            {"role": "tool", "tool_call_id": call_id, "name": function_name, "content": tool_output}
        ]
    )
    print(f" Final Synthesized Output: {final_response.choices[0].message.content}")

# === PHASE D: Explicit API Failure Tracking ===
print("\n Forcing intentional system validation error tracking...")
try:
    client.chat.completions.create(
        model="non-existent-model-9999",
        messages=[{"role": "user", "content": "Force a 404 block."}]
    )
except Exception as e:
    print(f" Safely trapped exception: {e}")
```

---

## Lessons Learned

1. **Decoupled Telemetry Architecture**: Attempting to launch memory-isolated telemetry loops (`px.launch_app`) within temporary python execution states causes host engine collapse. Using detached **Docker network ports** ensures persistent telemetry ingestion regardless of file lifecycle failures.
2. **OpenAPI Output Matrix**: The OpenAI response schema formats completion items inside array lists (`choices[]`, `tool_calls[]`) to support parallel execution parameters. Array index anchors (``) must be declared explicitly to process nested data objects without throwing memory structural exceptions.
3. **Passive Hook Optimization**: OpenTelemetry allows complete application visibility without explicitly altering model generation variables. The runtime wraps your API engine, extracting payload attributes silently without logging or exposing private endpoint access credentials.

## Cost Tracking & Budget Auditing

In a production MLOps environment, monitoring token spend prevents unexpected API billing spikes. The Arize Phoenix container reads token usages directly out of the OpenTelemetry metadata payloads (`llm.usage.prompt_tokens` and `llm.usage.completion_tokens`).

### How to View Costs in Your Dashboard:
1. Open **`http://localhost:6006`** and click on your **Traces** tab.
2. Click the **Columns** button on the top right of your trace stream data table.
3. Check the box for **Cost (\$)** and **Total Tokens**.
4. You will now see an explicit dollar spend calculated live for every single agent execution turn.

### Setting Up a Cost Evaluation Script
To explicitly alert or fail a build if an agent executes an expensive recursive loop, you can extract the live token usage directly from your telemetry provider inside your Python app:

```python
# To inspect what Phoenix is logging to Docker locally, you can pull the raw span data:
import phoenix as px
px_client = px.Client(endpoint="http://localhost:6006")

# Query the local database for the last run agent metrics
spans_df = px_client.get_spans_dataframe()
if not spans_df.empty and "llm.usage.total_tokens" in spans_df.columns:
    total_spend_tokens = spans_df["llm.usage.total_tokens"].sum()
    print(f"Lab Session Audit: Total tokens captured across all turns: {total_spend_tokens}")
```
