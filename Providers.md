Aludel supports cloud and local providers through a shared configuration model, while preserving provider-specific behavior in `config`. Each provider is a different reagent: same apparatus, different temperament.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/4b47a8c5-594e-4cf4-b66a-d9cb7487d45e" />

## Comparison

| Provider | Deployment | API Key | Best Fit | Vision Support |
|----------|------------|---------|----------|----------------|
| OpenAI | Cloud | Required | Fast setup and broad model coverage | Yes, with PDF-to-image conversion |
| Anthropic | Cloud | Required | Strong long-form and document workflows | Yes, with native PDF support |
| Google Gemini | Cloud | Required | Broad hosted model coverage with Gemini | Yes |
| Ollama | Local | Not required | Local development and private evaluation | Yes, via ImageMagick conversion |

## Configuration Shape

All providers follow the same top-level shape, which keeps the outer vessel familiar even when the contents change:

```json
{
  "provider": "openai | anthropic | google | ollama",
  "model": "provider-specific-model",
  "config": {},
  "pricing": null
}
```

## Provider Examples

### OpenAI

Requires the `OPENAI_API_KEY` environment variable.

```json
{
  "provider": "openai",
  "model": "gpt-4o",
  "config": {
    "temperature": 0.7,
    "max_tokens": 1000
  }
}
```

Common models: `gpt-4o`, `gpt-4o-mini`, `gpt-3.5-turbo`, `o1`, `o1-mini`

### Anthropic

Requires the `ANTHROPIC_API_KEY` environment variable.

```json
{
  "provider": "anthropic",
  "model": "claude-sonnet-4-5-20250929",
  "config": {
    "temperature": 0.7,
    "max_tokens": 1000
  }
}
```

Common models in the seeded setup include `claude-sonnet-4-5-20250929` and `claude-haiku-4-5-20251001`.

### Google Gemini

Requires the `GOOGLE_API_KEY` environment variable.

```json
{
  "provider": "google",
  "model": "gemini-2.5-flash",
  "config": {
    "temperature": 0.7,
    "max_tokens": 1024
  }
}
```

Common models in the seeded setup include `gemini-2.5-flash` and `gemini-2.5-pro`.

### Ollama

No API key is required. Ollama runs locally and is well suited to private experiments and fast iteration.

```bash
ollama pull llama3.1:8b
```

```json
{
  "provider": "ollama",
  "model": "llama3.1:8b",
  "config": {
    "temperature": 0.8,
    "num_ctx": 4096
  }
}
```

## Common Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `temperature` | float | 0.7 | Randomness (0.0-2.0) |
| `max_tokens` | integer | 1000 | Max output length |
| `top_p` | float | 1.0 | Nucleus sampling |

Additional provider-specific parameters:

- OpenAI: `frequency_penalty`, `presence_penalty`, `seed`
- Anthropic: `top_k`
- Google Gemini: provider-specific model controls supported by the Google adapter
- Ollama: `num_ctx`, `num_predict`, `repeat_penalty`

## API Keys

Keys are read from the environment and are not stored in the database:

```bash
export OPENAI_API_KEY=sk-...
export ANTHROPIC_API_KEY=sk-ant-...
export GOOGLE_API_KEY=...
```

## Cost Tracking

Cost is estimated automatically from token counts and provider pricing data. By default, Aludel resolves built-in per-model rates from LLMDB, and a provider row can optionally override those rates with custom `input` and `output` pricing values.

Ollama models resolve to free by default.

## API Reference

```elixir
create_provider(attrs)
update_provider(provider, attrs)
delete_provider(provider)
get_provider!(id)
list_providers()
fetch_models(provider_type)
fetch_model_groups(provider_type)
default_pricing(provider, model)
```
