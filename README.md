# CrewAI Response Email Draft Generator

An AI-powered email drafting tool built with [CrewAI](https://github.com/joaomdmoura/crewAI) and OpenAI. Given an incoming email, an AI agent automatically composes a professional, clear, and effective response.

## How It Works

A single CrewAI `Agent` is assigned the role of **Email Drafter**. It receives the input email as a `Task`, then uses an LLM (OpenAI GPT) to generate a well-structured reply. The agent and task are orchestrated by a `Crew`.

## Project Structure

```
├── CrewAI_Response_Email_Draft_Generator.ipynb   # Main notebook
├── requirements.txt                               # Python dependencies
└── README.md
```

## Setup

### Prerequisites

- Python 3.9+
- An [OpenAI API key](https://platform.openai.com/api-keys)

### Running in Google Colab (recommended)

1. Open the notebook in Google Colab.
2. Store your OpenAI API key as a Colab secret named `OpenAI` (**Secrets** panel in the left sidebar).
3. Run all cells.

### Running Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/crewai-email-draft-generator.git
   cd crewai-email-draft-generator
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Set your OpenAI API key as an environment variable:
   ```bash
   export OPENAI_API_KEY="sk-..."   # Linux / macOS
   set OPENAI_API_KEY=sk-...        # Windows CMD
   $env:OPENAI_API_KEY="sk-..."     # PowerShell
   ```

4. Replace the `userdata.get('OpenAI')` line in the notebook with:
   ```python
   OpenAI_API = os.environ['OPENAI_API_KEY']
   ```

5. Launch Jupyter and run the notebook:
   ```bash
   jupyter notebook
   ```

## Usage

Pass any incoming email string to `EmailDrafter().run()`:

```python
crew = EmailDrafter()
result = crew.run({"input_email": your_email_text})
print(result)
```

The agent will return a professionally drafted reply.

## Example

**Input email** — a thank-you note from a project manager.  
**Output email** — a polished, contextual reply acknowledging the collaboration and offering future support.

## Tech Stack

| Library | Purpose |
|---------|---------|
| [crewai](https://github.com/joaomdmoura/crewAI) | Multi-agent orchestration framework |
| [crewai-tools](https://github.com/joaomdmoura/crewAI-tools) | Extended tool support for CrewAI agents |
| [openai](https://github.com/openai/openai-python) | LLM backend (GPT models) |

## License

MIT
