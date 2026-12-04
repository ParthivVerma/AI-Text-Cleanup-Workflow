# Portfolio notes

## Suggested resume entry (use after you have run and tested the project)

**AI-Powered Text Cleanup & Structuring Workflow | Python, Gemini API, Streamlit, JSON, Pandas**
- Built an LLM-powered workflow to transform unstructured messages and notes into cleaned, structured information.
- Integrated the Gemini API with prompt-based extraction, JSON parsing, and schema validation for summaries, categories, priorities, and action items.
- Developed a Streamlit interface with JSON and CSV export to make extracted information easy to review and reuse.

## Be ready to explain

1. What is an LLM API? It lets an application send a prompt to a hosted language model and receive generated output.
2. Why JSON? It gives downstream code predictable keys and data types.
3. Why validate the response? Models can return malformed or incomplete output; validation catches some of those failures.
4. What is prompt injection? Text supplied as data may contain instructions; the prompt tells the model to treat source text as data, not commands.
5. What are limitations? Hallucinations, ambiguous source text, API availability/cost, and privacy risks.

Do not claim model training or production deployment. This project uses an existing LLM through an API.
