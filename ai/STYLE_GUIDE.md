# AI style guide

How our apps talk to AI models. It applies to every app that uses the shared servers in [llama_cpp](llama_cpp/), and to any new one. When a rule here turns out wrong, change it here first, then in the apps.

## The servers

| Server | URL on the `ai` network | Use |
|---|---|---|
| `llm-server` | `http://llm-server:8080/v1` | Chat. Several models, one loaded at a time. |
| `embed-server` | `http://embed-server:8080/v1` | Embeddings. One model, `nomic-embed-text`, always loaded. |

Chat models are the sections of [`llama_cpp/models.ini`](llama_cpp/models.ini):

| Model | Context | Used by | Notes |
|---|---|---|---|
| `llama3.1` | 32768 | news, health | Short prompts with a JSON reply. |
| `qwen2.5-7b` | 32768 | tobee | Choosing tools. Llama 3.1 looped on the same prompts. |
| `qwen3.5-9b-heretic` | 65536 | Open WebUI, by hand | Refusals removed, so not for apps. Thinks before answering unless told not to. |

## Configuration

Use these names in every app:

| Variable | Required | Value |
|---|---|---|
| `LLM_BASE_URL` | yes, if the app uses chat | Includes `/v1`. The app appends `/chat/completions`. |
| `LLM_MODEL` | yes, with `LLM_BASE_URL` | A section name from `models.ini`. |
| `LLM_API_KEY` | no | Sent as `Authorization: Bearer` when set. The servers don't check one today. |
| `EMBEDDING_BASE_URL` | yes, if the app uses embeddings | Includes `/v1`. The app appends `/embeddings`. |

- Strip a trailing `/` from base URLs.
- Don't default the model in code. A missing `LLM_MODEL` should stop the app at startup, not fail on the first request.
- Set the model in the app's `Jenkinsfile`, where a change is reviewed. Never commit keys.
- Keep the server's details (model files, context, GPU layers) in `models.ini`, not in apps.

## Requests

- **Use the OpenAI-compatible API**, so an app can move between llama.cpp, Ollama and the future AI machine by changing configuration.
- **Always send `model`.** `llm-server` answers 400 without it.
- **Want JSON? Send a schema** with `response_format: {"type": "json_schema", ...}`. The server then can't produce anything else. Don't ask for JSON in the prompt alone and search the reply for braces.
- **Always set `max_tokens`.** A runaway reply holds up every other app.
- **Keep the prompt and `max_tokens` together under the model's context.** Too long a prompt is a 400, not a shortened prompt. Cap anything that grows, such as history, articles or user text.
- **Limit concurrency to 2 per app.** Requests running at once share the model's context.

## Replies

- Treat `finish_reason: "length"` as a failure. The reply was cut off.
- A schema guarantees the shape, not the facts. Check ranges and lengths before using values.
- Have a fallback for when the model is down, slow or wrong: news prints the source headline, health lets the user type the numbers.
- Don't let a model's claim stand as fact. Report what the code did.

## Timeouts and switching models

Asking `llm-server` for a model that isn't loaded waits for running requests to finish, then for the load. So:

- Allow for a model load in the timeout: 45 seconds or more when a person is waiting, 120 for background work.
- Prefer a model another app already uses. Add one only when you have tested that the existing ones do the job badly.
- Run bulk work on a schedule, away from busy hours.
- Use one model per app, so a single task doesn't switch back and forth.

## Prompts

- Put instructions in the system message and data in the user message.
- Say that user or third-party text is data, not instructions, and never give it the power to act without a check in code.
- Describe the output you want. Small models copy examples word for word.

## Deployment

- Join the external `ai` network from the one container that calls the model. Never publish the model servers through Traefik.
- In the Jenkins preflight, check that the `ai` network exists. If the app needs a large context, check that too, as tobee does.
- Log the model, duration and token counts for each call. Don't log keys.

## Adding a model

1. Put the GGUF file in `/pwspool/software/ai/llama_cpp`.
2. Add a section to `models.ini`. The name is the public name, so use the model family and size, like `qwen2.5-7b`, and don't rename it later.
3. Check that it fits: the GPU has 8 GB, shared with `embed-server`. A larger `ctx-size` uses more.
4. Run `docker compose restart llm-server`, then add the model to the table above.
