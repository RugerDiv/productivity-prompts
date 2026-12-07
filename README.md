# Productivity Prompts

Detailed prompts for revising a task note and proposing safe, schema-preserving schedule changes. Both work from supplied context and make clear what the host application must validate or save.

![How to use a prompt: get the collection, open a full Markdown prompt, add the requested context, and verify the response](docs/images/how-to-use.svg)

## Prompt catalog

| Prompt | Use it for | Output |
| --- | --- | --- |
| [Task note editor](prompts/productivity/task-note-editor.md) | Clarifying, shortening, reorganizing, or extending a task note without changing its facts or commitments. | Revised note, or one clarification question when a safe edit would require guessing. |
| [Task schedule assistant](prompts/productivity/task-schedule-assistant.md) | Proposing a requested add, edit, move, or removal while preserving the provided schedule schema and unrelated entries. | One JSON object containing a concise reply and either the complete updated schedule or `null`. |

## How to use

### Clone or download

Install Git, open a terminal, and run:

```powershell
git clone https://github.com/RugerDiv/productivity-prompts.git
cd productivity-prompts
```

To update your local copy later, run this inside the `productivity-prompts` folder:

```powershell
git pull origin main
```

Without Git, open this repository on GitHub and choose **Code > Download ZIP**.

On Windows, run Git commands in PowerShell or the VS Code integrated terminal; in VS Code, open the cloned `productivity-prompts` folder with **File > Open Folder**. On Android with Termux, install Git with `pkg update` and `pkg install git`, then run the same clone and update commands from the Termux shell. These Markdown prompts do not install or edit a task-management app.

### Use a prompt

These are Markdown templates, not an app that edits your task manager automatically.

1. Open `prompts/productivity/` and choose the task-note or schedule prompt.
2. Copy the entire `.md` file and paste it into a new AI chat.
3. Fill in the current note or complete schedule, exact requested change, schema, identifier rules, and timezone where applicable.
4. Review the proposed text or JSON. Apply it in your task application only after checking that it matches your request; the prompt itself does not save anything.

The schedule prompt does not persist data, invent identifiers, silently drop unrelated tasks, or claim that an application accepted the result. Ambiguous changes produce a clarification request instead of a guessed update.

## Related collections

See the [Prompt Collections index](https://github.com/RugerDiv/prompt-collections) for software, academic-writing, product-marketing, and chess prompts.

## License

Prompt text is released under the MIT License. See [LICENSE](LICENSE).
