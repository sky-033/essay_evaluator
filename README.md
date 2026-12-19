# Essay Evaluator (LangGraph Parallel Workflow)

A Jupyter Notebook implementation of a parallel LLM **Essay Evaluator** built with **LangGraph** and **Google Gemini** (`langchain-google-genai`).

## Architecture

1. **Fan-out (`START`)**: Sends the input essay simultaneously to three evaluation nodes:
   - `evaluate_language` — Evaluates grammar, vocabulary, and style.
   - `evaluate_analysis` — Evaluates depth of analysis and argument quality.
   - `evaluate_thought` — Evaluates clarity of thought and logical structure.
2. **Structured Output**: Each evaluator node uses Pydantic (`EvaluationSchema`) with `with_structured_output()` to return `feedback` and `score` (`0–10`).
3. **State Reducer**: `individual_scores` uses `Annotated[list[int], operator.add]` so parallel node scores are merged without overwriting.
4. **Fan-in (`final_evaluation`)**: Summarizes all three feedbacks into `overall_feedback` and computes `avg_score`.

## Setup

1. Install dependencies:
   ```bash
   pip install langgraph langchain-google-genai python-dotenv pydantic ipykernel
   ```
2. Copy `.env.example` to `.env` and add your Gemini API key:
   ```bash
   cp .env.example .env
   ```
3. Open and run `essay_evaluator.ipynb` in Jupyter / VS Code.
