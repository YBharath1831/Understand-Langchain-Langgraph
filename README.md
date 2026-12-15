# LangGraph and LangChain Workflows

This repository contains notebooks that demonstrate LangGraph and LangChain
workflow patterns:

- [`langgrah.ipynb`](./langgrah.ipynb) classifies customer feedback, generates a
  recommendation, and requests human review when urgency or risk is high.
- [`langchain.ipynb`](./langchain.ipynb) implements a multi-step customer
  support agent that moves through warranty collection, issue classification,
  and resolution. It also demonstrates handoffs between workflow steps.

## Requirements

- Python (the notebook was configured with Python 3.11)
- Jupyter support in VS Code or another Jupyter environment
- A Google Gemini API key
- Internet access to install the Python packages and call Gemini

## Setup

Open a notebook and select a Python environment to use as its kernel.
The notebooks were configured with Python 3.11.

For `langgrah.ipynb`, install the dependencies by running its first cell or
run this command in the selected environment:

```powershell
python -m pip install langchain langgraph langchain-google-genai langchain-community langchain-core
```

For `langchain.ipynb`, install and run the dependencies from the notebook.
The notebook prompts for `GOOGLE_API_KEY` and initializes Gemini with
`init_chat_model("google_genai:gemini-3.5-flash-lite")`.

Do not paste an API key into notebook source or commit it to source control.
Both notebooks use `gemini-3.5-flash-lite`.

## Customer feedback workflow

Run the notebook cells from top to bottom:

1. Install packages and enter the Gemini API key.
2. Configure the Gemini chat model and feedback state.
3. Define the analysis and recommendation nodes.
4. Build and compile the graph with an in-memory checkpointer.
5. Submit the sample feedback in the graph invocation cell.
6. If the graph pauses for human review, run the final cell to review the
   recommendation, enter an approval or replacement, and resume the graph.

`langgrah.ipynb` follows this flow:

```text
START -> analyze_feedback -> recommend_action
                              |
                              +-- High risk or urgency -> human_review -> END
                              |
                              +-- Otherwise -------------------------> END
```

The analysis node returns sentiment, category, urgency, and risk. The
recommendation node uses those values to suggest next steps. Human review is
triggered only when urgency or risk is exactly `High`.

## Customer support workflow and handoffs

`langchain.ipynb` uses a stateful support agent to handle a conversation across
three steps:

```text
warranty_collector -> issue_classifier -> resolution_specialist
                              |
                              +-- Handoff back to an earlier step if corrected
```

The notebook defines `SupportState.current_step` as the handoff property. It
stores the active workflow step as one of:

- `warranty_collector`
- `issue_classifier`
- `resolution_specialist`

Each tool call can update `current_step` with `langgraph.types.Command`. The
handoff occurs when:

- `record_warranty_status` moves the conversation to `issue_classifier`.
- `record_issue_type` moves the conversation to `resolution_specialist`.
- `go_back_to_warranty` hands the conversation back to warranty verification.
- `go_back_to_classification` hands the conversation back to issue
  classification.

The `apply_step_config` model middleware reads `current_step`, validates the
required state, replaces the system prompt, and exposes only the tools for that
step. `InMemorySaver` preserves the thread's state and completed handoffs
between the notebook's turns.

## Checkpoint behavior

The notebook uses LangGraph's `InMemorySaver`. The final cell resumes the
interrupted graph using the same `config` and `thread_id` as the invocation
cell. Keep the kernel running between those cells; restarting it clears the
in-memory checkpoint, so the graph must be run again.
