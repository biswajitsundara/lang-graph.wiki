## The Script
```python
def demo_hello_world_graph():

    # 1. Define your Graph State (memory structure)
    class State(TypedDict):
        message: str

    # 2. Define a Node
    def hello_world_node(state: State) -> dict:
        return {"message": f"Hello {state['message']}"}

    # 3. Build the Graph
    graph = StateGraph(State)

    graph.add_node("hello_node", hello_world_node)
    graph.add_edge(START, "hello_node")
    graph.add_edge("hello_node", END)

    # 4. Compile the Graph
    app = graph.compile()

    visualize_and_display_graph(app, filename="graph0.png")

    result = app.invoke({"message": "Alia"})
    print(result["message"])
```

---

## Step 1: Define the State

```python
class State(TypedDict):
    message: str
```

Every LangGraph starts with a **State**.

Think of the **State** as the application's shared memory.

It stores the information that nodes read and update during execution.

In this example, the state contains a single field:

```python
{
    "message": "Alia"
}
```

---

## Step 2: Create a Node

```python
def hello_world_node(state: State) -> dict:
    return {"message": f"Hello {state['message']}"}
```

A **Node** is simply a Python function.

It:

- Receives the current state.
- Performs some logic.
- Returns the updated state.

Input:

```python
{
    "message": "Alia"
}
```

Output:

```python
{
    "message": "Hello Alia"
}
```

Notice that the node only updates the `message` field.

---

## Step 3: Create the Graph

```python
graph = StateGraph(State)
```

Here we create a graph using our `State` definition.

Now LangGraph knows what data will be shared between all nodes.

---

## Step 4: Add the Node

```python
graph.add_node("hello_node", hello_world_node)
```

This registers a node named **hello_node**.

```
Node Name      Function

hello_node  ──► hello_world_node()
```

---

## Step 5: Connect the Nodes

```python
graph.add_edge(START, "hello_node")
graph.add_edge("hello_node", END)
```

Edges define the execution flow.

```
START
   │
   ▼
hello_node
   │
   ▼
 END
```

Execution always starts at **START**.

It then moves to **hello_node**.

Finally, it reaches **END**.

---

## Step 6: Compile the Graph

```python
app = graph.compile()
```

During compilation, LangGraph converts the graph definition into an executable application.

Think of it as:

```
Blueprint
     │
     ▼
Compile
     │
     ▼
Runnable Application
```

---

## Step 7: Visualize the Graph
This is a custom util method
```python
visualize_and_display_graph(app, filename="graph0.png")
```

This generates a visual representation of the workflow.

```
START
   │
   ▼
hello_node
   │
   ▼
 END
```

---

## Step 8: Execute the Graph

```python
result = app.invoke({"message": "Alia"})
```

Execution begins at **START**.

The initial state is:

```python
{
    "message": "Alia"
}
```

LangGraph passes this state to `hello_node`.

The node updates the state to:

```python
{
    "message": "Hello Alia"
}
```

The workflow then reaches **END**.

---

## Step 9: Read the Result

```python
print(result["message"])
```

Output:

```text
Hello Alia
```

---

## Execution Flow

```text
Input State
{
    "message": "Alia"
}
        │
        ▼
START
        │
        ▼
hello_node
        │
        ▼
{
    "message": "Hello Alia"
}
        │
        ▼
END
```

---

## Key Takeaways

- **State** stores the shared data used throughout the workflow.
- **Node** is a function that reads and updates the state.
- **Edges** define the execution flow between nodes.
- **Compile** converts the graph into an executable application.
- **Invoke** starts the workflow by passing in the initial state.