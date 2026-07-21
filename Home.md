## What is LangGraph?
LangGraph is an open-source framework for building stateful, multi-agent AI applications.
* Represents AI workflows as a graph of connected nodes
* where each node performs an operation and transitions to the next node.

### The problem
The Simple Chains (lang chain)
```console
Input -> Step 1 -> Step 2 -> Step 3 -> Output
```
* The problem is it can't loop back
* No state between steps, so step2 doesn't know what happened at step 1
* No conditional routing, so we can't go from step1 to step3 based on conditions
* Incase anything goes wrong and it crashes, we loose all the progress
 
### The solution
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


### 1. Benefits of LangGraph?
* **Cyclical Workflows**: LangGraph supports loops. This allows the AI agents to plan, execute, review their work, and retry tasks if they fail.
* **State Management**: provides built-in, persistent memory across the entire workflow, preventing agents from losing context mid-task.
* **Multi-Agent Systems**: It acts as an agent orchestrator, coordinating multiple AI agents to collaborate and accomplish a common objective.
* **Human-in-the-Loop**: We can pause the execution, let a human review or edit an AI’s draft, and resume the process based on approval

### 2. Why LangGraph?
* Make decisions
* Call multiple tools
* Retry if something fails
* Remember previous steps
* Loop until a task is complete
* Coordinate multiple AI agents

### 3. LangGraph Usecase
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

