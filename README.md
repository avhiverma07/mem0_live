# Mem0 Live

A small project built to experiment with **Mem0 and persistent AI memory**.

The idea is simple: instead of losing context after every conversation, the application stores useful information and retrieves it when it becomes relevant again.

## What it does

* Stores memories from conversations
* Retrieves relevant memories when needed
* Uses **Mem0** for memory management
* Uses **Qdrant** as the vector database
* Provides a simple **Streamlit** interface
* Keeps memory data locally during development

## Tech Stack

* Python
* Mem0
* Qdrant
* Streamlit
* uv

## Project Structure

```text
mem0_live/
├── app.py
├── memory_agent.py
├── pyproject.toml
├── uv.lock
├── flow.excalidraw
├── notebooks/
├── .streamlit/
├── .mem0/
└── qdrant_data/
```

### Main files

**`app.py`**

The Streamlit application and user interface.

**`memory_agent.py`**

Handles the memory-related logic and interaction with Mem0.

**`notebooks/`**

Contains experiments and testing done while building the project.

**`flow.excalidraw`**

Project flow/architecture diagram.

## Setup

Clone the repository:

```bash
git clone git@github.com:avhiverma07/mem0_live.git
cd mem0_live
```

Install the dependencies:

```bash
uv sync
```

Then configure the API keys required by the project.

## Run

Start the Streamlit app:

```bash
uv run streamlit run app.py
```

The app will open locally in your browser.

## Local Data

Mem0 and Qdrant create local data while the application is running.

These directories are kept out of Git:

```text
.mem0/
qdrant_data/
```

They contain local/runtime data and don't need to be pushed to the repository.

## Current Status

This is mainly a learning and experimentation project around persistent AI memory.

I'm using it to understand how memory systems work with LLM applications and how retrieved memories can be used to maintain context across conversations.

## Future Ideas

* Improve memory retrieval
* Add memory management controls
* Experiment with different LLMs
* Improve the UI
* Add user-specific memories
* Test memory retrieval quality

## Author

Avinash Verma

GitHub: https://github.com/avhiverma07
