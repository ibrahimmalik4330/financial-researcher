# Financial Researcher

An AI-powered financial research assistant built with [CrewAI](https://crewai.com) that provides comprehensive company analysis and market insights using multiple AI agents.

## Features

- 🔍 **Automated Research**: AI agents conduct thorough company research using web search
- 📊 **Market Analysis**: Comprehensive analysis of company performance and market outlook
- 📝 **Report Generation**: Professional, well-structured reports in Markdown format
- 🤖 **Multi-Agent System**: Specialized researcher and analyst agents working together

## Prerequisites

- Python >=3.10 <3.13
- [UV](https://docs.astral.sh/uv/) package manager
- OpenAI API key
- Serper API key (for web search)

## Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/ibrahimmalik4330/financial-researcher.git
   cd financial-researcher
   ```

2. **Install UV** (if not already installed)

   ```bash
   pip install uv
   ```

3. **Install dependencies**

   ```bash
   crewai install
   ```

4. **Set up environment variables**

   Copy the example environment file and add your API keys:

   ```bash
   cp .env.example .env
   ```

   Then edit `.env` and add your API keys:
   - `OPENAI_API_KEY` - Get from [OpenAI Platform](https://platform.openai.com/api-keys)
   - `SERPER_API_KEY` - Get from [Serper.dev](https://serper.dev/)
   - `GEMINI_API_KEY` (optional) - Get from [Google AI Studio](https://makersuite.google.com/app/apikey)

## Usage

Run the financial researcher from the project root:

```bash
crewai run
```

The default configuration researches Apple Inc. To customize the company:

1. Edit [src/financial_researcher/main.py](src/financial_researcher/main.py)
2. Modify the `inputs` dictionary with your desired company

```python
inputs = {
    'company': 'Your Company Name'
}
```

The generated report will be saved to `output/report.md`.

## Project Structure

```
financial_researcher/
├── src/
│   └── financial_researcher/
│       ├── config/
│       │   ├── agents.yaml      # Agent configurations
│       │   └── tasks.yaml       # Task definitions
│       ├── tools/
│       │   └── custom_tool.py   # Custom tools (if any)
│       ├── crew.py              # Crew setup and orchestration
│       └── main.py              # Entry point
├── output/                      # Generated reports
├── knowledge/                   # Knowledge base (optional)
├── .env.example                 # Example environment variables
└── pyproject.toml              # Project dependencies
```

## Customization

### Agents

Modify [src/financial_researcher/config/agents.yaml](src/financial_researcher/config/agents.yaml) to customize:

- Agent roles and goals
- LLM models used
- Agent capabilities

### Tasks

Modify [src/financial_researcher/config/tasks.yaml](src/financial_researcher/config/tasks.yaml) to customize:

- Research focus areas
- Analysis depth
- Report structure

### Tools

Add custom tools in [src/financial_researcher/tools/custom_tool.py](src/financial_researcher/tools/custom_tool.py)

## How It Works

1. **Research Agent**: Searches the web for company information, news, and market data
2. **Analyst Agent**: Processes the research and creates a comprehensive report
3. **Sequential Process**: Agents work in sequence, each building on the previous agent's work
4. **Output**: A professional markdown report with executive summary, analysis, and insights

## Support

For questions or issues:

- CrewAI Documentation: [docs.crewai.com](https://docs.crewai.com)
- CrewAI GitHub: [github.com/joaomdmoura/crewai](https://github.com/joaomdmoura/crewai)
- CrewAI Discord: [discord.com/invite/X4JWnZnxPb](https://discord.com/invite/X4JWnZnxPb)

## License

This project is open source and available under the MIT License.
