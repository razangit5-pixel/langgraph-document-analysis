# Document Analysis Pipeline with LangGraph

A small LangGraph workflow that analyzes a text document using shared state and reducers. It uses simple Python rules, not a language model, so no API key is needed.

## Workflow

```
START → extract_keywords → analyze_sentiment → generate_stats → END
```

| Node | What it does |
|---|---|
| `extract_keywords` | Looks for: ai, machine learning, data, python, automation |
| `analyze_sentiment` | Labels the text Positive, Negative or Neutral using word lists |
| `generate_stats` | Counts words and sentences |

## State

| Field | Type | Update behavior |
|---|---|---|
| `document` | `str` | Input text, not changed by the nodes |
| `findings` | `list[str]` | Appended to by each node (`add` reducer) |
| `status` | `str` | Overwritten by each node |

## Setup

```bash
pip install langgraph pydantic jupyter
```

## Run

1. Open `Document_Analysis_Pipeline _LangGraph.ipynb` in VS Code or JupyterLab.
2. Select the Python environment where the packages are installed.
3. Run all cells from top to bottom.

To analyze your own text:

```python
result = graph.invoke({"document": "Python makes data automation great."})
print(result["status"])
print(result["findings"])
```

## Limitations

- Keyword and sentiment matching also match parts of words (for example, "ai" matches "email").
- Sentiment only checks whether each listed word appears, and ignores negation such as "not great".
- Sentences are estimated by counting `.`, `!` and `?`.
