Templates with variable interpolation executed across multiple LLM providers.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/0912e192-20cf-4f89-a7bd-98ad5dedb048" />

## Structure

- **name** - String identifier
- **description** - Purpose
- **template** - Text with `{{variables}}`
- **tags** - Array of strings (optional)
- **project_id** - Foreign key (optional)

## Creating Prompts

```elixir
Aludel.Prompts.create_prompt(%{
  name: "Gandalf's Light",
  template: "{{language}}! Speak, friend, and enter:\n\n{{code}}",
  tags: ["you-shall-not-pass", "fellowship"]
})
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

Edits create immutable versions automatically. Each `update_prompt/2` creates new `PromptVersion` row.

Version comparison available in **Evolution** tab:
- Success rate by version
- Latency/cost trends
- Test suite performance

## Tags and Projects

```elixir
# Tags
tags: ["summarization", "articles"]
Aludel.Prompts.list_prompts_by_tag("summarization")

# Projects (grouping)
{:ok, project} = Aludel.Prompts.create_project(%{name: "Marketing"})
Aludel.Prompts.create_prompt(%{project_id: project.id, ...})
```

## API Reference

```elixir
# CRUD
create_prompt(attrs)
update_prompt(prompt, attrs)  # Creates new version
delete_prompt(prompt)
get_prompt!(id)
list_prompts()

# Versioning
list_versions(prompt)
get_version!(id)
revert_to_version(prompt, version_id)

# Variables
extract_variables(template)
```
