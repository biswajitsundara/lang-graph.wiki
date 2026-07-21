## 1. What is LangGraph?
LangGraph is an open-source framework for building stateful, multi-agent AI applications.
* Represents AI workflows as a graph of connected nodes
* where each node performs an operation and transitions to the next node.

### I. The problem
The Simple Chains (lang chain)
```text
Input -> Step 1 -> Step 2 -> Step 3 -> Output
```
* **No loops** – Once a step is completed, the workflow cannot return to a previous step.
* **No shared state** – Each step has limited awareness of what happened in earlier steps (step 3 doesn't know what happened in step 1)
* **No conditional routing** – The workflow always follows the same path and cannot skip or branch based on conditions (we can't go from step1 to step3 based on conditions)
* **Limited fault tolerance** – If the workflow fails midway, progress may be lost unless additional recovery mechanisms are implemented.
 
### II. The solution
LangGraph models an AI application as a graph of connected nodes instead of a fixed sequence.

```text
      ┌───────────────┐
      │               ▼
A ───► B ───────────► C
      │
      │ (Condition)
      ▼
      D
      │
      └──────────────► B
```
- **Conditional routing** – Choose the next node based on the current state or execution result (from B -> D )
- **Cycles and loops** – Return to previous nodes to retry or continue processing until a task is completed. (from D -> loop back to B)
- **Persistent state** – Maintain shared state throughout the workflow, allowing every node to access and update relevant information.
- **Resilient execution** – Track workflow progress so execution can be resumed or recovered more effectively after failures.


## 2. LangGraph Features

### I. Key Features
- **Durable State** – Survives crashes and resumes execution from the last checkpoint.
- **Built-in Persistence** – Supports persistence with databases such as SQLite and PostgreSQL without requiring custom database code.
- **Human-in-the-Loop** – Provides first-class support for pausing workflows, waiting for human input, and resuming execution.
- **Production Ready** – Used in production by organizations such as Uber and LinkedIn.

### II. The three pillars
- **State:** Represents the shared data that the workflow tracks and updates throughout execution.

- **Nodes:** Functions that perform specific tasks by reading and updating the state.

- **Edges:** Connections between nodes that define the execution flow, including sequential steps, conditional routing, and loops.

```python
# 1. State Definition
class AgentState(TypedDict):  #Define the shared state
    ...
         │
         ▼
# 2. Create StateGraph
graph = StateGraph(AgentState)
         │
         ▼

# 3. Add nodes
graph.add_node("process", process_fn)
         │
         ▼

# 4. Add Edges
graph.add_edge(START, "process") #Connect the nodes
         │
         ▼

# 5. Compile the graph
app = graph.compile()
```
### III. State Definition Examples
| Field | Behavior |
|--------|----------|
| `current_step: str` | **Replaced** each time the value is updated. |
| `messages: Annotated[list, add_messages]` | **Appended** to the existing list (`[a] + [b] → [a, b]`). |
| `token_count: Annotated[int, operator.add]` | **Accumulated** by summing values (`5 + 3 → 8`). |


## 3. Real world Usecases
- **Customer Support Bot** – Handles ticket creation, retrieves customer information, escalates issues when needed, and follows up until the issue is resolved.
- **Research Agent** – Searches multiple sources, evaluates the results, refines its search, and iterates until it finds a satisfactory answer.
- **Code Review Agent** – Reviews code, identifies issues, suggests improvements, and re-validates the code after changes are made.
- **Approval Workflows** – Manages multi-step approval processes with human-in-the-loop support, allowing workflows to pause for hours or days and resume from where they left off.

### I. Example: Travel Booking Agent
Suppose a user asks:

> **"Book me the cheapest flight from Bangalore to Delhi for tomorrow."**

Instead of relying on a single AI prompt, LangGraph orchestrates multiple specialized agents:
- One agent understands the user's request.
- Another searches for available flights.
- Another compares prices and selects the best option.
- Another requests user confirmation.
- Another books the ticket.
- Another sends the booking confirmation.

Each agent updates the **shared state**, and LangGraph determines which agent should execute next based on the current state and the outcome of the previous step.

```text
Step 1 → Understand Request
Step 2 → Search Flights
Step 3 → Compare Prices
Step 4 → Ask for Confirmation
Step 5 → Book Ticket
Step 6 → Send Confirmation
```

### II. Conditional Routing Example

Suppose no flights are available.

Instead of terminating the workflow, LangGraph routes the execution to an alternative path.

```text
Search Flights
      │
Flight Available?
 ┌────┴────┐
 │         │
Yes        No
 │          │
 ▼          ▼
Book     Search Alternative
              │
              ▼
      Better Option Found?
          │          │
         Yes         No
          │           │
          ▼           ▼
 Ask User    End with Message
```


## 4. LangChain vs. LangGraph

### I. Workflow Model

**LangChain**
- Built around **chains**, where data flows sequentially from one step to the next using LCEL.
- Best suited for **predictable, linear workflows** that do not require looping or branching.

```text
Input → Step A → Step B → Step C → Output
```

**LangGraph**
- Built around **graphs** composed of **nodes**, **edges**, and a **shared state**.
- Supports **conditional routing**, **loops**, **dynamic execution paths**, and **multi-agent orchestration**.
- Can retry failed steps, revisit previous nodes, or route execution based on the current state.

```text
        ┌───────────────┐
        │               ▼
A ───► B ───────────► C
      │
      ▼
      D
      │
      └──────────────► B
```



### II. State Management

**LangChain**
- Manages memory by passing previous inputs or messages through the chain.
- Suitable for simple conversational memory and linear workflows.

**LangGraph**
- Uses a **centralized shared state**.
- Every node can read and update the state, making it ideal for complex, stateful workflows.



### III. Human-in-the-Loop

**LangChain**
- Pausing and resuming execution requires custom implementation and is not a built-in capability.

**LangGraph**
- Provides built-in support for:
  - Checkpointing
  - Pause and resume
  - Human approval workflows
  - Time travel (rewinding execution to a previous checkpoint)

For example, a workflow can pause to wait for a manager's approval before executing a sensitive action and resume later from the same point.


### IV. Summary

#### Use **LangChain** when:

- Building simple sequential workflows
- One-shot question answering
- Basic RAG pipelines
- No loops or conditional routing are required
- Rapid prototyping

#### Use **LangGraph** when:

- Building stateful AI applications
- Coordinating multiple AI agents
- Implementing conditional routing and loops
- Creating self-correcting workflows
- Supporting human-in-the-loop approvals
- Developing production-grade AI agents