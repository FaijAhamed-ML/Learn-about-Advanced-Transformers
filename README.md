# Learn About Advanced Transformers

Hands-on practice with GPT models through the **OpenAI Python API**. The notebook records my path from old, broken code to working calls, errors included.

## Notebook

[`try_openAI_api.ipynb`](try_openAI_api.ipynb)

## What I learned

| Problem | Fix |
|---|---|
| `gpt-3.5-turbo` returned a deprecation error | Switch to a newer model |
| `max_tokens` not supported | Use `max_completion_tokens` |
| `temperature=0.7` not supported by the model | Use the default |
| `openai.ChatCompletion` removed in `openai>=1.0` | Use `client = OpenAI()` and `client.chat.completions.create()` |
| The reply came back empty with a 150-token limit | Raise the limit to 1000 to leave room for visible output |
| API keys written in code | Load them from a `.env` file with `python-dotenv` |

The notebook also includes an example of the Responses API (`client.responses.create`).

## Setup

```bash
git clone https://github.com/FaijAhamed-ML/learn-about-advanced-transformers.git
cd learn-about-advanced-transformers
pip install openai python-dotenv notebook
```

Create a `.env` file in the project folder:

```
OPENAI_API_KEY=your_api_key_here
```

Add `.env` to your `.gitignore` so the key is never committed. API calls may be billed to your account.

## Run

```bash
jupyter notebook try_openAI_api.ipynb
```

The last section (from `%pip install`) is the clean, working version. Earlier cells show the mistakes and fixes, so some of them fail on purpose or by design of the newer library. Run the cells individually rather than using **Run All**.

## Author

**Faijahamed**, BSc (Hons) IT (Artificial Intelligence) undergraduate at SLIIT
GitHub: [FaijAhamed-ML](https://github.com/FaijAhamed-ML)
