## What is LangGraph?
LangGraph is an open-source framework for building stateful, multi-agent AI applications.
* Represents AI workflows as a graph of connected nodes
* where each node performs an operation and transitions to the next node.

### 1. The problem
The Simple Chains (lang chain)
```console
Input -> Step 1 -> Step 2 -> Step 3 -> Output
```
* The problem is it can't loop back
* No state between steps, so step2 doesn't know what happened at step 1
* No conditional routing, so we can't go from step1 to step3 based on conditions
* Incase anything goes wrong and it crashes, we loose all the progress
 
### 2. The solution
The solution is lang graph.
```console
A -----> B -------> C
         | (condition)
         ▼
         D (loop back to B)
```
* Conditional routing: From node B, based on the condition it can come to node D
* Cycles and loops:  and then loop back to node B
* Every node carries a persistent state

### 3. Core features
* Make decisions
* Call multiple tools
* Retry if something fails
* Remember previous steps
* Loop until a task is complete
* Coordinate multiple AI agents

## LangGraph Features

### 1. Key Features
* Durable State: Survive crashes, resumes from checkpoint
* Built in persistence: SQLite, Postgres - no custom DB code
* Human in the loop: First class interrupt/resume support
* Production ready: Companies like Uber, Linkedin are using this in production

### 2. The three pillars
1. State : What the agent knows/tracks
2. Nodes: Functions that process state
3. Edges: Connections between nodes

```console
// StateGraph

define state ---------> Create graph -----------> Add nodes --------------------> Add edges --------------> Compile
AgentState(TypedDict)   StateGraph(AgentState)    graph.add_node("process", fn)   graph.add_edge(START,..)  app = graph.compile()


//State Definition
current_step: str     -> replaced each time (old -> new)

messages: Annotated[list, add_messages] -> values accumulated [a]+[b] -> [a,b]

token_count: Annotated[int, operator.add] -> numbers sum 5+3 -> 8

```

### 1. Benefits of LangGraph?
* **Cyclical Workflows**: LangGraph supports loops. This allows the AI agents to plan, execute, review their work, and retry tasks if they fail.
* **State Management**: provides built-in, persistent memory across the entire workflow, preventing agents from losing context mid-task.
* **Multi-Agent Systems**: It acts as an agent orchestrator, coordinating multiple AI agents to collaborate and accomplish a common objective.
* **Human-in-the-Loop**: We can pause the execution, let a human review or edit an AI’s draft, and resume the process based on approval


### 3. Real world Usecases
* Customer support bot -> Handles ticket creation, escalation, follow up
* Research agent -> Searches, evaluates, iterates until satisfied
* Code review -> Analyzes, suggests, re checks after changes
* Approval workflows -> Workflows keeping human in loop even after multiple days

#### Example
Let's say the user says `Book me the cheapest flight from Bangalore to Delhi for tomorrow.`
* One agent understands the request, another searches for flights, another compares prices, 
* another handles booking, another processes payment, and another sends the confirmation.
* Each agent updates the shared state, and LangGraph decides which agent should execute next based on the outcome of the previous step.
```console
Step 1 → Understand request
Step 2 → Check flight API
Step 3 → Find cheapest flights
Step 4 → Ask user to confirm
Step 5 → Book ticket
Step 6 → Send confirmation
```
* Let's say while searching the flight, the flights are not available, it will go for alternative option
```console
Search Flight
      │
Flight Available?
 ┌────┴────┐
 Yes      No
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
 Ask User      End with Message
```
### 4. What is Graph?
A graph is simply a collection of nodes connected by edges.

* Node = one task
* Edge = tells the AI where to go next

```console
START
   │
   ▼
Understand Question
   │
   ▼
Is more information needed?
      │
  ┌───┴────┐
 Yes      No
  │         │
Search    Answer
  │         │
  └────┬────┘
       ▼
      END
```

### 5. LangChain vs LangGraph?
* Workflow Model
    * **LangChain** is built around chains, data flows sequentially from step A -> step B -> step C using LCEL
    * Works best for predictable single flow tasks where we don't need to stop and loop back
    * **LangGraph** is built around graphs composed of nodes, edges, and a central state
    * supports loops, conditional branching, and dynamic re-routing.
    * retry a failed step, reflect on its output, or route tasks back and forth dynamically.
* State Management
   * **LangChain** handles memory in a liner fashion (passing previous messages/inputs along the chain)
   * **LangGraph** Uses centralized state management so every node can inspect and update persistent state dictionary
* Human in Loop
   * **LangChain** It's difficult to pause and resume
   * **LangGraph** supports checkpointing, time travel (rewinding execution), and human-in-the-loop pauses 
   * (e.g., stopping for human approval before executing a sensitive action)
* Summary
  * Use lang chain when - simple chains, one shot Q&A, RAG pipelines, no loops needed, prototype phase
  * Use lang graph when  - stateful workflows, multi turn agents, self correcting loops, human in loop, production agents

