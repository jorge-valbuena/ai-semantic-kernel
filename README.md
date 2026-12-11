# Semantic Kernel — Getting Started

A hands-on introduction to [Microsoft Semantic Kernel](https://learn.microsoft.com/semantic-kernel/) (Python). The project walks through building a kernel, connecting an LLM service (Azure OpenAI or OpenAI), loading a **prompt-based plugin** from disk, and invoking one of its **semantic functions**.

Everything runs from a single Jupyter notebook: `00-getting-started.ipynb`.

## What the notebook does

1. Installs / imports the `semantic-kernel` SDK.
2. Creates a `Kernel` instance.
3. Reads LLM settings from `.env` via the helper classes in `services.py` and `samples/service_settings.py`, and selects the service (`OpenAI`, `AzureOpenAI`, or `HuggingFace`; defaults to **AzureOpenAI**).
4. Registers a chat-completion service on the kernel (`AzureChatCompletion` or `OpenAIChatCompletion`).
5. Loads the `FunPlugin` folder as a plugin with `kernel.add_plugin(...)`.
6. Invokes a joke function with `KernelArguments(input="time travel to dinosaur age", style="super silly")` and prints the result.

## Project files

### `00-getting-started.ipynb`
The main tutorial notebook described above. Run the cells top to bottom.

### `services.py`
Defines the `Service` enum (`OpenAI`, `AzureOpenAI`, `HuggingFace`) used by the notebook to pick which LLM connector to configure.

### `samples/service_settings.py`
`ServiceSettings` helper — loads `.env` with `python-dotenv` and exposes all OpenAI / Azure OpenAI settings (keys, endpoint, deployment names, API version) as attributes.

### `FunPlugin/`
A prompt-based plugin. Each subfolder is one semantic function made of two files:

| Function | Purpose | Inputs |
| --- | --- | --- |
| `Jokes` | Writes exactly one G-rated, workplace-safe joke about a topic | `input` (subject), `style` (optional hint) |
| `Excuses` | Turns a scenario into a creative/funny excuse for your boss | `input` (event) |
| `Limerick` | Writes a funny limerick about a person | `name` (default "Bob"), `input` (default "Dogs") |

- `skprompt.txt` — the prompt template; `{{$input}}`, `{{$style}}`, `{{$name}}` are filled from `KernelArguments`.
- `config.json` — function description, execution settings (`max_tokens`, `temperature`, `top_p`, penalties) and input-variable definitions.

The final cell invokes `plugin["Jokes"]` with `input="time travel to dinosaur age"` and `style="super silly"`.

### `.env.example`
Template for credentials. Copy it to `.env` and fill in your values (see below). `.env` is gitignored.

## Prerequisites

- Python 3.10+ (a `.venv` already exists in this folder)
- An Azure OpenAI resource with a **chat deployment** (e.g. `gpt-4o-mini`), or an OpenAI API key
- VS Code with the Jupyter extension (or any Jupyter environment)

## Setup

```bash
source .venv/bin/activate
pip install -U semantic-kernel python-dotenv ipykernel
```

Then copy the credential template and edit it:

```bash
cp .env.example .env
```

### Environment variables (Azure OpenAI — default)

| Variable | Purpose |
| --- | --- |
| `GLOBAL_LLM_SERVICE` | `AzureOpenAI`, `OpenAI`, or `HuggingFace` (defaults to AzureOpenAI if unset) |
| `AZURE_OPENAI_ENDPOINT` | Resource endpoint, e.g. `https://<resource>.cognitiveservices.azure.com/` |
| `AZURE_OPENAI_API_KEY` | API key |
| `AZURE_OPENAI_CHAT_DEPLOYMENT_NAME` | Chat model deployment used by the notebook |
| `AZURE_OPENAI_TEXT_DEPLOYMENT_NAME` | Text completion deployment (not used by this notebook) |
| `AZURE_OPENAI_EMBEDDING_DEPLOYMENT_NAME` | Embedding deployment (not used by this notebook) |
| `AZURE_OPENAI_API_VERSION` | API version, e.g. `2024-12-01-preview` |

For plain OpenAI instead, set `GLOBAL_LLM_SERVICE="OpenAI"` plus `OPENAI_API_KEY`, `OPENAI_CHAT_MODEL_ID`, etc. (the notebook's configuration cell lists all options).

## Running

1. Activate the venv and install the packages above.
2. Open `00-getting-started.ipynb` in VS Code and select `.venv` as the kernel.
3. Skip the `%pip install` cell if you already installed into the venv.
4. Run all cells — the final cell prints a generated joke.

Try the other functions too:

```python
excuse = await kernel.invoke(plugin["Excuses"], KernelArguments(input="I missed the deadline"))
limerick = await kernel.invoke(plugin["Limerick"], KernelArguments(name="Alice", input="loves cats"))
```

## References

- [Semantic Kernel documentation](https://learn.microsoft.com/semantic-kernel/)
- [Semantic Kernel Python samples](https://github.com/microsoft/semantic-kernel/tree/main/python/samples/getting_started)
- [Plugins and semantic functions](https://learn.microsoft.com/semantic-kernel/concepts/plugins/)
