# Customer Support AI - Multi-Agent System

An AI-powered customer support system built with **CrewAI** that uses multiple cooperating agents to handle customer inquiries and ensure response quality.

## Overview

This project implements a multi-agent workflow where:

1. A **Senior Customer Support Representative** agent handles the initial customer inquiry, researching and drafting a comprehensive response.
2. A **Support Quality Assurance Specialist** agent reviews the drafted response for accuracy, completeness, and tone before it is sent to the customer.

The agents collaborate in a pipeline — the support agent drafts, and the QA agent refines — producing polished, high-quality customer responses.

## Tech Stack

- **CrewAI** - Multi-agent orchestration framework
- **LiteLLM** - LLM gateway for model routing
- **Groq** - LLM inference provider (Llama 3.1 8B Instant)
- **CrewAI Tools** - Web scraping and search utilities

## Project Structure

```
customer_support/
└── main.ipynb    # Main notebook with agent definitions, tasks, and execution
```

## How It Works

### Agents

| Agent | Role | Description |
|-------|------|-------------|
| Customer Support Rep | Inquiry Handler | Researches and drafts detailed responses to customer questions using available tools and documentation |
| QA Specialist | Response Reviewer | Reviews drafted responses for completeness, accuracy, tone, and proper sourcing |

### Tools

- **ScrapeWebsiteTool** - Scrapes CrewAI documentation to provide accurate, reference-backed answers to customer questions

### Workflow

1. A customer inquiry is received with context (customer name, contact person, question).
2. The Support Agent researches the question using documentation scraping tools.
3. The Support Agent drafts a comprehensive response.
4. The QA Agent reviews the response for quality, accuracy, and tone.
5. A final, polished response is produced.

## Setup

### Prerequisites

- Python 3.11+
- A Groq API key

### Installation

```bash
pip install crewai litellm crewai[tools]
```

### Configuration

Set your Groq API key as an environment variable:

```bash
export GROQ_API_KEY="your-api-key-here"
```

### Usage

Open `main.ipynb` in Jupyter Notebook or JupyterLab and run the cells sequentially. You can customize the input by modifying the `inputs` dictionary:

```python
inputs = {
    "customer": "YourCompany",
    "person": "Contact Name",
    "inquiry": "Your customer question here"
}
result = crew.kickoff(inputs=inputs)
```

## Example

The included example simulates a query from **DeepLearningAI** (Andrew Ng) asking for help with setting up a CrewAI Crew with memory. The system researches the CrewAI docs and produces a detailed, QA-reviewed response.

## License

This project is for educational and demonstration purposes.
