# LangGraph Customer Feedback Workflow

This folder contains [`langgrah.ipynb`](./langgrah.ipynb), a LangGraph notebook
that classifies customer feedback, generates a recommendation, and requests
human review when the assessed urgency or risk is high.

## Requirements

- Python (the notebook was configured with Python 3.11)
- Jupyter support in VS Code or another Jupyter environment
- A Google Gemini API key
- Internet access to install the Python packages and call Gemini

## Setup

Open `langgrah.ipynb` and select the Python environment you want to use as its
kernel. Install the notebook dependencies by running its first cell, or run
this command in the selected environment:

```powershell
python -m pip install langchain langgraph langchain-google-genai langchain-community langchain-core
```

Run the API-key cell next. It securely prompts for a key and sets
`GOOGLE_GENAI_API_KEY` for the current notebook kernel. Do not paste the key
into notebook source or commit it to source control.

The model is configured in the notebook as `gemini-3.5-flash-lite`.

## Workflow

Run the notebook cells from top to bottom:

1. Install packages and enter the Gemini API key.
2. Configure the Gemini chat model and feedback state.
3. Define the analysis and recommendation nodes.
4. Build and compile the graph with an in-memory checkpointer.
5. Submit the sample feedback in the graph invocation cell.
6. If the graph pauses for human review, run the final cell to review the
   recommendation, enter an approval or replacement, and resume the graph.

The graph follows this flow:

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

## Checkpoint behavior

The notebook uses LangGraph's `InMemorySaver`. The final cell resumes the
interrupted graph using the same `config` and `thread_id` as the invocation
cell. Keep the kernel running between those cells; restarting it clears the
in-memory checkpoint, so the graph must be run again.
