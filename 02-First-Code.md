```python
## Install Langgraph
%pip install -U langgraph
```

   

```python
from typing import Dict, TypedDict
from langgraph.graph import StateGraph
```


```python
# 1. Define the State (Data structure only)
class AgentState(TypedDict):
    message: str

# 2. Define the Node (A standalone function)
def greeting_node(state: AgentState) -> AgentState:
    """Simple node that adds a message to the state"""
    state['message'] = "Hey " + state['message'] + ", how is your day going?"
    return state
```


```python
graph = StateGraph(AgentState)
graph.add_node('greeter', greeting_node)
graph.set_entry_point('greeter')
graph.set_finish_point('greeter')
app = graph.compile()
```


```python
from IPython.display import Image, display
display(Image(app.get_graph().draw_mermaid_png()))
```


    
![png](output_4_0.png)
    



```python
result = app.invoke({"message": "Biswa"})
```


```python
result['message']
```




    'Hey Biswa, how is your day going?'




```python

```
