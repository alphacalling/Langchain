# LangChain Learning Project

This repository contains small LangChain examples covering OpenAI, Ollama, data ingestion, transformation, embeddings, vector stores, and a Streamlit application.

## 1. Prerequisites

Install the following before starting:

- Python 3.11 or newer
- Git
- VS Code with the Python and Jupyter extensions
- Ollama, only if you want to run the local model example

Check Python and Git from PowerShell:

```powershell
python --version
git --version
```

## 2. Create and activate a virtual environment

Run these commands from the repository root:

```powershell
python -m venv virtual_env
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\virtual_env\Scripts\Activate.ps1
```

After activation, PowerShell should show `(virtual_env)` at the start of the prompt. A virtual environment keeps this project's packages separate from the global Python installation.

If the environment already exists, only activation is needed:

```powershell
.\virtual_env\Scripts\Activate.ps1
```

Upgrade pip and install the project dependencies:

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The important packages in this project are:

- `langchain`: chains, prompts, models, output parsers, and integrations
- `langchain-openai`: OpenAI model integration
- `langchain_google_genai`: Google Gemini integration
- `langchain-ollama`: connection to models running through Ollama
- `langchain_community`: community loaders and integrations
- `ipykernel`: lets Jupyter and VS Code use this virtual environment as a notebook kernel
- `streamlit`: web UI framework used by `2-ollama/app.py`
- `python-dotenv`: loads local settings from `.env`
- `bs4`: BeautifulSoup support for HTML parsing

## 3. Configure the Jupyter kernel

`ipykernel` is the Python kernel that executes notebook cells. Register this environment once:

```powershell
python -m ipykernel install --user --name langchain-env --display-name "Python (LangChain)"
```

In VS Code, open a notebook such as `1-openAI/app.ipynb`, select **Python (LangChain)** as the kernel, and run cells. If the kernel is missing, confirm that the environment is activated and repeat the registration command.

## 4. Configure environment variables

Create or update `.env` in the repository root. Do not commit this file or share API keys.

Example:

```dotenv
# Add the provider key required by the example you are running.
OPENAI_API_KEY=your-openai-key
GOOGLE_API_KEY=your-google-key

# LangSmith tracing used by the current Ollama app.
LANGCHAIN_API_KEY=your-langsmith-key
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=langchain-learning
```

Only define provider keys for services you use. LangSmith is LangChain's observability platform: it can record traces, prompts, model calls, outputs, latency, and errors so chains are easier to debug. The current Ollama app reads the LangSmith values during startup, so define the three `LANGCHAIN_*` variables before launching that app. For a fully local app without LangSmith, remove or guard those assignments in `2-ollama/app.py` first.

## 5. Run the Ollama Streamlit application

Ollama runs language models locally. Install Ollama, start it, download the model used by the app, and verify it:

```powershell
ollama serve
```

Keep that terminal open. In a second PowerShell terminal, activate the environment and run:

```powershell
.\virtual_env\Scripts\Activate.ps1
ollama pull qwen2.5-coder:3b
ollama run qwen2.5-coder:3b
```

Press `Ctrl+C` after the model responds, then start Streamlit from the repository root:

```powershell
streamlit run .\2-ollama\app.py
```

Streamlit prints a local URL, normally `http://localhost:8501`. Open it in a browser, enter a question, and the app will invoke the Ollama model through a LangChain prompt chain.

## 6. Work with the notebooks

With the virtual environment activated, start JupyterLab if needed:

```powershell
python -m jupyter lab
```

The folders are organized as follows:

| Folder              | Topic                                |
| ------------------- | ------------------------------------ |
| `1-openAI`          | OpenAI and notebook examples         |
| `2-ollama`          | Local Ollama model and Streamlit app |
| `3-dataIngestion`   | Loading source data                  |
| `4-dataTransformer` | Splitting and transforming documents |
| `5-embeddings`      | Converting text into vectors         |
| `6-vectorStore`     | Storing and searching embeddings     |
| `7-project`         | Larger end-to-end example            |

## 7. Useful commands

```powershell
# Confirm which Python is active
python -c "import sys; print(sys.executable)"

# Check installed packages
python -m pip list

# Stop the virtual environment
deactivate
```

## Troubleshooting

- **Activation is blocked:** run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in the current PowerShell session, then activate again.
- **ModuleNotFoundError:** activate `virtual_env` and run `python -m pip install -r requirements.txt`.
- **Notebook uses the wrong Python:** select the `Python (LangChain)` kernel in VS Code.
- **Ollama connection error:** make sure Ollama is running with `ollama serve` and that `qwen2.5-coder:3b` is installed with `ollama list`.
- **LangSmith tracing error:** check `LANGCHAIN_API_KEY`, `LANGCHAIN_TRACING_V2`, and `LANGCHAIN_PROJECT` in `.env`. The current Ollama script expects these values at startup.
