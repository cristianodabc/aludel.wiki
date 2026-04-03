Templates with variable interpolation executed across multiple LLM providers.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/0912e192-20cf-4f89-a7bd-98ad5dedb048" />

## Structure

- **name** - String identifier
- **description** - Purpose
- **tags** - Array of strings (optional)
- **project_id** - Foreign key to a typed `:prompt` project (optional)

`template` is authored through prompt versions. The prompt itself is the stable container, while each template revision is stored as a separate immutable `PromptVersion`.

## Creating Prompts

```elixir
Aludel.Prompts.create_prompt(%{
  name: "Gandalf's Light",
  tags: ["you-shall-not-pass", "fellowship"]
})

{:ok, prompt} =
  Aludel.Prompts.create_prompt(%{
    name: "Gandalf's Light",
    tags: ["you-shall-not-pass", "fellowship"]
  })

Aludel.Prompts.create_prompt_version(
  prompt,
  "{{language}}! Speak, friend, and enter:\n\n{{code}}"
)
```

## Variable Syntax

`{{variable_name}}` - Alphanumeric and underscores only, case-sensitive.

Valid: `{{article}}`, `{{user_input}}`, `{{item1}}`
Invalid: `{{user input}}`, `{{user-input}}`

Variables extracted automatically:

```elixir
Aludel.Prompts.extract_variables("Translate {{text}} to {{language}}")
# => ["text", "language"]
```

Provide variable values as map:

```elixir
%{"text" => "Hello", "language" => "Spanish"}
# Result: "Translate Hello to Spanish"
```

## Versioning

Edits create immutable versions automatically when the template changes. The current prompt body is always represented by the latest `PromptVersion`, while older versions remain available for comparison.

Version comparison available in **Evolution** tab:
- Success rate by version
- Latency/cost trends
- Test suite performance

## Tags and Projects

```elixir
# Tags
tags: ["summarization", "articles"]

# Projects (grouping)
{:ok, project} = Aludel.Projects.create_project(%{name: "Marketing", type: :prompt})
Aludel.Prompts.create_prompt(%{project_id: project.id, ...})
```

Projects are typed. Prompt screens create and display `:prompt` projects, while suite screens use separate `:suite` projects.

## API Reference

```elixir
# CRUD
create_prompt(attrs)
update_prompt(prompt, attrs)
delete_prompt(prompt)
get_prompt!(id)
list_prompts()
list_prompts(params)

# Versioning
create_prompt_version(prompt, template)
get_prompt_with_versions!(id)
get_prompt_version!(id)

# Variables
extract_variables(template)
```
