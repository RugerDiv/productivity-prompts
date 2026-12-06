# Productivity Prompts

Detailed prompts for revising a task note and proposing safe, schema-preserving schedule changes. Both work from supplied context and make clear what the host application must validate or save.

## Prompt catalog

| Prompt | Use it for | Output |
| --- | --- | --- |
| [Task note editor](prompts/productivity/task-note-editor.md) | Clarifying, shortening, reorganizing, or extending a task note without changing its facts or commitments. | Revised note, or one clarification question when a safe edit would require guessing. |
| [Task schedule assistant](prompts/productivity/task-schedule-assistant.md) | Proposing a requested add, edit, move, or removal while preserving the provided schedule schema and unrelated entries. | One JSON object containing a concise reply and either the complete updated schedule or `null`. |

## How to use

1. Provide the task title, current note, schedule group, and exact requested edit for a note change.
2. For schedule changes, provide the complete current schedule, its schema, identifier rules, timezone, and relevant constraints.
3. Copy the full prompt and inspect the proposed output before accepting it in the host application.

The schedule prompt does not persist data, invent identifiers, silently drop unrelated tasks, or claim that an application accepted the result. Ambiguous changes produce a clarification request instead of a guessed update.

## Related collections

See the [Prompt Collections index](https://github.com/RugerDiv/prompt-collections) for software, academic-writing, product-marketing, and chess prompts.

## License

Prompt text is released under the MIT License. See [LICENSE](LICENSE).
