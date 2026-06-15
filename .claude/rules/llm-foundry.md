## LLM and Microsoft Foundry Guidance

If an app uses LLMs or generative AI models, structure the AI layer around Microsoft Foundry.

Treat a feature as LLM-based when code, plans, or requirements include any of these signals:

- chat completions, responses, assistants, agents, prompt flows, or tool-calling
- SDK clients for OpenAI-compatible, Azure OpenAI, Foundry, Anthropic, Mistral, Cohere, Gemini, or local model APIs
- variables such as `model`, `deployment_name`, `messages`, `prompt`, `system_prompt`, `temperature`, or `max_tokens`
- calls that send user text or documents to a model and receive generated text, JSON, summaries, classifications, or extracted fields

## Required Direction

- Prefer Microsoft Foundry project structure and model configuration for LLM features.
- Keep model endpoints, deployment names, API versions, and provider choices in configuration or environment variables.
- Use managed identity or Entra ID authentication where supported.
- Never hardcode keys, tokens, connection strings, endpoints, or model secrets.
- Keep prompts and model adapters isolated from UI and business logic.
- Add tests around prompt inputs, model adapter behavior, failure handling, and fallback messages.
- If the LLM handles user data, documents, or external APIs, classify the project as at least Yellow zone and run security review.

## Planning Rule

During planning, ask what the model should do, what inputs it receives, what output format users need, and what data sensitivity applies. Do not ask the engineer to pick a model first unless they already want to.

## Implementation Rule

When existing code already uses an OpenAI-compatible client, such as `client.chat.completions.create(...)`, treat that as an LLM call and evaluate whether it should be wrapped in the project's Foundry AI adapter instead of used directly from UI or route code.
