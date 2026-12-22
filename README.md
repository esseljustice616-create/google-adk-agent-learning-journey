# Google ADK: My Agent Development Learning Journey

## About This Project

This repository documents my practical learning journey with Google's Agent Development Kit (ADK).

My goal is to understand how to build, configure, test, and improve AI agents using Python and configuration files.

I use this project to learn by building real examples. I will document my progress, challenges, experiments, and lessons.

## Project Structure

```text
adk-workspace/
├── my_first_Agent/
│   ├── agent.py
│   └── __init__.py
├── my_config_agent/
│   └── root_agent.yaml
├── requirements.txt
└── .gitignore
```

Local files such as `.env`, `.adk`, and `.venv` are excluded from Git.

## Projects

### 1. My First Agent — Python

This is my first Python-based ADK agent.

**Agent name:** Twin Justice

**Current features:**

- Uses Google's ADK `Agent` class.
- Uses LiteLLM to connect to Groq models.
- Supports a primary model and a fallback model.
- Uses custom instructions for communication, honesty, safety, and privacy.
- Uses Simplified Technical English (ASD-STE100) as its default communication style.

### 2. My Config Agent — YAML

This project explores agent configuration through YAML.

The configuration includes:

- Agent name
- Description
- Instructions
- Model selection

The model field is still a placeholder. This example needs further configuration before it is ready to run.

## Python Agent vs YAML Agent: What I Learned

One important lesson from this project is that Python-based and YAML-based agents can both create functional AI agents with Google ADK.

The main difference is not whether they can build an agent. It is the level of control, flexibility, and complexity required by the workflow.

### YAML-Based Agent

YAML is a good starting point for beginners and developers who prefer a simpler configuration approach.

**Best suited for:**

- Beginners with limited coding experience.
- Simple agent workflows.
- Single-agent applications.
- Agents with clearly defined instructions and settings.
- Faster configuration with less Python code.

YAML makes it easier to define an agent without writing much Python code.

### Python-Based Agent

Python is a better choice when a project requires more control and custom logic.

**Best suited for:**

- Developers with some Python experience.
- Custom tools and external integrations.
- Input filters and output validation.
- Security functions and additional guardrails.
- Custom callbacks and workflow logic.
- More advanced multi-agent orchestration.

Python gives developers more freedom to implement custom behaviour and connect different components.

### Comparison

| Area | YAML | Python |
|---|---|---|
| Learning curve | Easier to start | Requires coding knowledge |
| Configuration | Declarative | Programmatic |
| Simple agents | Very suitable | Very suitable |
| Custom tools | Supported, depending on configuration | Greater flexibility |
| Security logic | Suitable for supported configuration options | Greater flexibility for custom logic |
| Input and output controls | Depends on supported features | Greater flexibility |
| Multi-agent systems | Possible with supported configurations | Greater programmatic control |
| Complex workflows | Best when configuration is sufficient | Better suited to custom workflows |

**My conclusion:**

Choose YAML when you want to configure a straightforward agent with less code.

Choose Python when you need greater control over the agent, custom tools, security, integrations, or complex workflows.

YAML is not limited to single-agent systems. Python is also not required for every advanced feature. The right choice depends on the capabilities supported by ADK and the needs of the project.

## Technologies

- Python
- Google Agent Development Kit (ADK)
- LiteLLM
- Groq
- YAML
- Git and GitHub

## Installation

### Requirements

- Python 3.11 or later
- Git
- A Groq API key for the Python agent

### Setup

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/google-adk-agent-learning-journey.git
cd google-adk-agent-learning-journey
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Configure your API credentials in the appropriate local `.env` file. Never upload API keys or passwords to GitHub.

## Running the Agents

Run the Python agent:

```bash
adk run my_first_Agent
```

Start the ADK development web interface:

```bash
adk web
```

These commands assume that the agent configuration and required credentials are complete.

## Learning Roadmap

- [ ] Install Python and Git.
- [ ] Create a Python virtual environment.
- [ ] Install Google ADK.
- [ ] Create a Python-based agent.
- [ ] Explore YAML-based agent configuration.
- [ ] Compare Python and YAML approaches.
- [ ] Add dependency tracking.
- [ ] Add Git ignore rules.
- [ ] Complete the YAML agent configuration.
- [ ] Explore custom tools.
- [ ] Explore multi-agent systems.
- [ ] Learn agent evaluation and testing.
- [ ] Explore deployment options.

## Learning Philosophy

I believe the best way to understand AI agent development is to build, test, break, and improve real systems.

This repository is a record of that process.

**This is a learning project. It will continue to evolve as I gain more experience with Google ADK.**
