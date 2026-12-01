# ConsoleX for Antigravity

Run your [ConsoleX](https://consolex.ai) tasks in Antigravity and check the results against your saved acceptance standard. The plugin puts the verdict and a link to the run in the conversation.

## Install the preview

You need Antigravity with native plugin support, the `agy` CLI, `python3` (3.9 or later), and a ConsoleX account on a paid plan. This preview requires a ConsoleX backend that supports the `antigravity` runtime. The delivery flow was verified in Antigravity App 2.33.0 against a development backend.

```sh
agy plugin install https://github.com/EvalsOne/consolex-antigravity-plugin
```

Open Antigravity, find **ConsoleX** under **Customizations → Installed**, and start a new conversation in your task's project. Type `/consolex-login` and approve the code in ConsoleX. If your preview uses a development server, type `/consolex-login <API URL>` with that server's address.

## Run a task

```text
/consolex-tasks
/consolex-start <task UUID>
```

When the task has automatic checks enabled, an explicit delivery like this is submitted for checking:

```markdown
## ConsoleX delivery
- Deliverable: this reply

## Needs your confirmation
- None
```

To deliver a local text file, use `- File: <path>` in place of the reply declaration. ConsoleX can request a bounded revision when the task's settings allow it.

## Schedule a task

Scheduling requires ConsoleX for Antigravity 0.2.0 and a compatible ConsoleX server. In the task’s **Run in a coding agent…** dialog, select Antigravity. Under **Run on a schedule**, choose a recurrence and time zone, then copy the command into a conversation in the task’s Antigravity project. Open **Automations**, review the paused entry and its project permissions, then enable it. Keep the App open and the computer awake. To replace the schedule from ConsoleX, pause it in the App first.

Each trigger opens a new conversation for the saved ConsoleX task. The plugin checks its delivery once and displays the verdict and run link. Review that result before asking for revisions.

| Command | Action |
| --- | --- |
| `/consolex-status` | Show your connection and tasks |
| `/consolex-tasks [search]` | Find a task |
| `/consolex-start <UUID> [-- request]` | Start a task in this conversation |
| `/consolex-schedule <UUID> -- CRON_TZ=<zone> <cron>` | Prepare a paused native Automation |
| `/consolex-add <UUID>` | Add a reusable `/cx-…` shortcut |
| `/consolex-remove <UUID or shortcut>` | Remove a local shortcut |
| `/consolex-check [off]` | Check the latest delivery or turn off automatic checks for this session |
| `/consolex-check <task UUID> Could you check this draft?` | Paste the draft in the same message or select a UTF-8 file with @. To include a reference, say “Check @draft.md against @notes.txt.” The agent returns the link to the new run. |
| `/consolex-check "<task name or UUID>" -- "<file path>"` | Queue an acceptance check on an existing UTF-8 text file without running a task. Up to 60,000 characters. Follow the returned Runs link for the result. |
| `/consolex-save [--open] [name]` | Prepare a task draft for your review |
| `/consolex-logout` | Disconnect this computer |
| `/consolex-checks` | Explain delivery and stage checks |

## What the plugin reads and sends

The plugin reads the active conversation's local transcript through Antigravity hooks. For a delivery check it sends ConsoleX the declared reply or text files, model and session identifiers, confirmation items, and captured tool calls and results. It skips private model thinking and redacts credential patterns from tool evidence. While a conversation works on a task (from the moment you start it there), the plugin also reports progress to ConsoleX at most every 30 seconds: the tool calls made since the task started with their results (the latest 80, shortened, credentials masked) and the messages you typed in that conversation since then (the latest 40, credentials masked). This happens before any delivery. Set `CONSOLEX_TOOL_EVIDENCE=off` to omit the tool calls and results; the delivery and your messages are still sent, because the check reads them as the request. Masking recognises secrets written as settings, passwords inside addresses, `Authorization` and `Cookie` headers, `curl -u`, private key blocks and issued key formats; it cannot recognise a secret that has no such shape. A conversation in which you never started a task sends nothing. Saving a conversation as a task is an explicit command and creates a reviewable draft.

Sign-in is shared with the other ConsoleX coding-agent plugins through `~/.consolex/credentials.json`. Antigravity session state is stored separately. Task-tool access remains subject to Antigravity's permissions and the task's ConsoleX settings. `consolex_list_profiles` and `consolex_get_profile` read your ConsoleX client and product profiles (read-only: a profile is changed only in ConsoleX), so the agent can write in a client's voice or from a product's facts outside a task.

## License

[MIT](LICENSE) · [Antigravity plugin documentation](https://antigravity.google/docs/plugins/)
