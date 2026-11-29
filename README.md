# LangGraph Resume Screening

An educational notebook exploring a resume-screening workflow with LangGraph and an OpenAI chat model. The workflow attempts to categorize experience, assess skills, and route an application to an interview, recruiter, or rejection response.

## Run the notebook

The notebook is designed for Google Colab:

1. Open [LangGraph.ipynb](./LangGraph.ipynb) in Colab.
2. Run the dependency-installation cell.
3. Add your OpenAI API key to Colab Secrets with the exact name `OpenAi` and grant the notebook access to it.
4. Run the remaining cells in order.

The model calls use your OpenAI API key and may incur usage charges. If you run the notebook outside Colab, replace the Colab-specific secret-loading code with an appropriate way to provide the key.

## Status and limitations

This is a work in progress. The notebook itself flags a graph-routing issue near the end; review and fix the graph edges before relying on its output. Model responses may also be inconsistent and need validation.

Do not use this prototype to make or automate real employment decisions. Any employment-related use requires appropriate legal, fairness, privacy, and human-review safeguards.
