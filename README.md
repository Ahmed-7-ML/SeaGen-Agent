<div align="center">

# 🌊 SeaGen Agent

**An autonomous deep-research agent that searches the web, academic papers and Wikipedia, writes a structured report, and exports it as a styled PDF, all from a Gradio web app.**

![Platform](https://img.shields.io/badge/Platform-Google%20Colab-39FF88?style=flat-square&labelColor=1A1036)
![Framework](https://img.shields.io/badge/Framework-LangChain%20%2B%20LangGraph-4FE3FF?style=flat-square&labelColor=1A1036)
![Models](https://img.shields.io/badge/Models-Groq%20%7C%20Cohere%20%7C%20OpenRouter-FF4FD8?style=flat-square&labelColor=1A1036)
![Search](https://img.shields.io/badge/Search-Tavily%20%2B%20ArXiv%20%2B%20Wikipedia-FFE15A?style=flat-square&labelColor=1A1036)
![UI](https://img.shields.io/badge/UI-Gradio-39FF88?style=flat-square&labelColor=1A1036)
![PDF](https://img.shields.io/badge/PDF-WeasyPrint-4FE3FF?style=flat-square&labelColor=1A1036)

<img src="assets/ui-research.png" alt="SeaGen Agent Research Workspace tab" width="100%">

</div>

<br>

**SeaGen Agent** is an autonomous research assistant. Type a topic, such as *Quantum Computing breakthroughs in 2025*, and it decides which tools to use, pulls in recent news, academic papers and background definitions, and compiles a comprehensive research report. A second tab turns that report into a professionally formatted, downloadable PDF.

## ✨ Features

| Feature | What it does |
|---|---|
| 🤖 **Multi-LLM support** | Fast integration with Groq (`openai/gpt-oss-120b`), Cohere (`command-a`) and OpenRouter endpoints |
| 🌐 **Real-time web search** | Tavily for news, benchmarks and active web trends |
| 🎓 **Academic papers** | ArXiv API for cutting-edge scientific research |
| 📚 **Encyclopedic context** | Wikipedia for foundational terms, concepts and history |
| 🔁 **Autonomous loop** | The agent reasons, calls a tool, reads the result and decides whether to search again or write |
| 📄 **Professional PDF engine** | Markdown report to styled PDF with Jinja2, Bleach and WeasyPrint |
| 🖥️ **Live execution logs** | Watch every tool call in real time in the Gradio UI |

## How a research run works

```mermaid
flowchart LR
    Q["Your topic"] --> A{"SeaGen Agent<br/>reason + act"}
    A -- "real-time info" --> T["Tavily<br/>web search"]
    A -- "research papers" --> X["ArXiv"]
    A -- "definitions" --> W["Wikipedia"]
    T --> A
    X --> A
    W --> A
    A -- "enough evidence" --> R["Markdown report"]
    R --> P["Jinja2 + Bleach<br/>+ WeasyPrint"]
    P --> D["Downloadable PDF"]
```

## The agent loop

SeaGen follows the **ReAct (Reasoning + Acting)** pattern, built with **LangChain** and orchestrated by **LangGraph**. Each turn the agent reasons about what is still missing, calls a tool, reads the result, and decides whether to keep searching or start writing the report.

| Tool | Source | Used for |
|---|---|---|
| 🌐 **Tavily search** | Tavily API | Real-time news, benchmarks and web trends |
| 🎓 **ArXiv** | ArXiv API | Academic and scientific papers |
| 📚 **Wikipedia** | Wikipedia wrapper | Background definitions, concepts and history |

## The web app

The Gradio interface has two tabs.

### 🔍 Research Workspace

| Element | Purpose |
|---|---|
| **Topic Search** | Enter the topic or question to research |
| **Run Autonomous Agent** | Starts the agent |
| **Agent Logs** | Live view of the steps and tool executions as they happen |
| **Final Research Report** | The finished report appears here once the run completes |

### 📄 PDF Exporter

<img src="assets/ui-exporter.png" alt="SeaGen Agent PDF Exporter tab" width="100%">

| Element | Purpose |
|---|---|
| **PDF Report Title** | Title printed on the PDF (default: `SeaGen Research Report`) |
| **Compile & Generate PDF** | Converts the report into a styled PDF |
| **Status** | Shows the progress or result of the compilation |
| **Download PDF Report** | Download the finished file |

## The PDF pipeline

| Step | Tool | What happens |
|---|---|---|
| 1. Convert | `markdown` | The Markdown report becomes HTML |
| 2. Sanitize | `bleach` | Unsafe tags and attributes are stripped |
| 3. Style | `jinja2` | The HTML is placed into `templates/reports.html` with print CSS |
| 4. Render | `weasyprint` | The styled HTML is rendered to a PDF in `reports/` |

## Quick start

You need free API keys for the providers you want to use:

| Key | Where to get it |
|---|---|
| `GROQ_API_KEY` | [console.groq.com](https://console.groq.com) |
| `COHERE_API_KEY` | [dashboard.cohere.com](https://dashboard.cohere.com) |
| `TAVILY_API_KEY` | [tavily.com](https://tavily.com) |

| Step | What to do |
|---|---|
| 1. Install | Install the dependencies (see below) |
| 2. Add keys | Set the keys as environment variables or in a `.env` file |
| 3. Launch | Run the notebook cells, or start the web app with `demo.launch(share=True)` |
| 4. Research | Open **Research Workspace**, enter a topic and click **Run Autonomous Agent** |
| 5. Export | Open **PDF Exporter**, set a title and click **Compile & Generate PDF** |

### Installation

```bash
pip install langchain langchain-groq langchain-community langgraph ddgs wikipedia "arxiv<4"
pip install langchain-cohere langchain-openrouter weasyprint jinja2 markdown bleach gradio
```

### Environment variables

```env
GROQ_API_KEY=your-groq-api-key
COHERE_API_KEY=your-cohere-api-key
TAVILY_API_KEY=your-tavily-api-key
```

> Never paste keys into a code cell or share a notebook that contains them.

### Launch the app

```python
demo.launch(share=True)
```

### Topics to try

| Topic | Tools likely used |
|---|---|
| Quantum Computing breakthroughs in 2025 | Tavily, ArXiv |
| What is retrieval-augmented generation and how is it evaluated? | Wikipedia, ArXiv |
| Latest benchmarks for open-weight LLMs | Tavily |
| History and current state of CRISPR gene editing | Wikipedia, Tavily |

## Tech stack

| Layer | Tool |
|---|---|
| Orchestration | LangChain, LangGraph (ReAct framework) |
| LLMs | Groq (`openai/gpt-oss-120b`), Cohere (`command-a`), OpenRouter |
| Frontend | Gradio |
| Data sources | Tavily, ArXiv, Wikipedia |
| PDF generation | WeasyPrint, Jinja2, Markdown, Bleach |

## Project structure

```text
.
├── Autonomous_Research_Agent.ipynb      # main notebook and Gradio execution script
├── templates/
│   └── reports.html     # Jinja2 template with base HTML and print CSS
├── reports/             # output folder for compiled HTML and PDF reports
├── assets/
│   ├── ui-research.png  # Research Workspace screenshot
│   └── ui-exporter.png  # PDF Exporter screenshot
└── README.md
```

## License

This project is licensed under the MIT License.

## Credits

Built as an autonomous research agent project using LangChain, LangGraph, Groq, Cohere, Tavily, ArXiv, Wikipedia and Gradio.
