# Prompt and Output Formatting

## Prompt structure
- State the task, context and audience.
- Specify the output format, length and language.
- Separate instructions from data with headings or tags.
- Include one realistic example when format matters.
- Say what to do when information is missing.

## JSON output
- Request only JSON: no preamble or code fences.
- Provide the schema, with field names, types and required fields.
- Use double quotes, no comments and no trailing commas.
- Use `null` for unknown values; do not invent them.
- List allowed values for enum fields.
- Use ISO 8601 for dates.
- Prefer your API's structured output feature when available.

Example:
```json
{"title": "Fix login bug", "priority": "high", "due": null}
```

## Validate
- Parse every response and check it against the schema.
- On failure, retry a limited number of times with the error message.
- Never execute output without checking it.

## Markdown output
- One `#` title; do not skip heading levels.
- Bullets for unordered items, numbers for steps.
- Tables only for comparing items across the same attributes.
- Fence code blocks and name the language.
- Use bold sparingly.

## Testing prompts
- Keep a small set of normal, edge and hostile inputs.
- Rerun it after each change.
- Version prompts with your code.
