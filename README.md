<img src="assets/icon.svg" width="48" height="48" alt="">

# standing-bot

A skill that turns a T3 Code thread into a standing bot. The bot stays, keeps its memory in a folder, checks in on a schedule, and hands the work to workers.

Site: https://wannaflyka.github.io/standing-bot/

Status: early. It was tested with Claude Code as the agent, inside T3 Code 0.1.9. The changes of versions 14, 15, 16 and 17 were tested inside T3 Code 0.1.13. A bot whose own thread runs on Pi 1.8.0 was tested inside T3 Code 0.1.13, with its check-in thread and its worker on Claude Code. A bot on Codex is not tested yet. T3 Code is the only host for now. Other hosts may come later, for example the Claude Code desktop app on its own.

## What it is

A standing bot is four things:

- one folder, which is its memory
- one T3 Code project on that folder
- one long-lived thread in that project, which is the bot
- scheduled check-ins, which run in a second thread of that project

All bots sit under one bots root. The file `AGENTS.md` in the root is a copy of `shared-rules.md`, and every bot loads it.

```
<bots root>/                 shared rules: AGENTS.md (CLAUDE.md is a symlink to it)
  <bot>/                     its own git repository
    AGENTS.md                the bot file: purpose, goal, key results, check-ins, rules
    NOW.md                   current view, at most 4,000 characters
    log/YYYY-MM-DD.md        append only
    notes/ + notes/INDEX.md  lasting knowledge
    results/                 what workers and leads hand in, with the evidence
    procedures/              step files for a check or a worker
    tmp/                     scratch, not in git, removed by age
    .claude/settings.json    the guard, for the threads on Claude Code
```

The bot is a front desk. It talks to you, keeps track and remembers. It does not do the work. Each task that you give it and that it hands off runs as its own T3 Code project with one thread. That thread has a row in the sidebar, and you can write to it there. A step of the bot's own rules, such as a removal or a rules update, goes to a worker thread. The bot reads the result. Only a check-in is done by the check-in thread itself. Once the result is logged, it settles that thread. The chat is not the memory. What matters goes into a file, and the thread can be reset at any time.

One optional chief bot sees the other bots and sends you one list a day of what waits on you.

The whole behaviour is two Markdown files and one settings file. There is no other code.

- `skills/standing-bot/SKILL.md`: setup, change, move, update, new bot, bot removal, worker report, project brief, project removal
- `skills/standing-bot/shared-rules.md`: how every bot behaves
- `skills/standing-bot/claude-settings.json`: the guard for Claude Code

## What you need

- [T3 Code](https://github.com/pingdotgg/t3code) with a coding agent set up in it. Claude Code is the one that was tested most. Pi was tested for the bot's own thread, with the check-in thread and the workers on Claude Code.
- git. The bots root and each bot folder are local git repositories.
- These T3 Code tools, which an agent has inside a T3 thread: `schedule_task`, `list_scheduled_tasks`, `run_scheduled_task_now`, `delete_scheduled_task`, `delegate_task`, `task_cancel`, `t3_thread_launch`, `t3_thread_send`, `t3_thread_read`, `t3_thread_organize`, `t3_project_create`, `t3_project_list`.
- For the worker that removes a bot, or removes or archives a finished project: `t3_project_read`, `t3_thread_list`, `t3_project_delete`, `t3_project_update`.
- For the cleanup in the check-in thread: `t3_thread_list`, and `t3_thread_organize` with the action `archive`.
- To name the agent of a role ("Agents"): `orchestrator_capabilities`, the fields `target` of `delegate_task` and `modelSelection` of `t3_thread_launch`, and `t3_thread_configure`.
- For the context reset and for a move: the field `freshContext` of `t3_thread_send`.
- The environment variable `T3CODE_THREAD_ID`.
- For the guard: the T3 Code MCP server is named `t3-code`, the thread id of a worker starts with `thread:delegated-task:`, and a hook command gets `CLAUDE_PROJECT_DIR`.
- These fields on T3 messages: `createdBy`, `creationSource`, `senderThreadId`, `messageId`, `runId`, `activeRunId`.

## Install

Claude Code:

```sh
claude plugin marketplace add wannaFlyKa/standing-bot
claude plugin install standing-bot@standing-bot
```

Or in a session, on Claude Code 2.1.275 or later:

```
/plugin install standing-bot --marketplace wannaFlyKa/standing-bot
```

Codex:

```sh
codex plugin marketplace add wannaFlyKa/standing-bot
codex plugin add standing-bot@standing-bot
```

Pi ([pi.dev](https://pi.dev)), as a Pi package:

```sh
pi install git:github.com/wannaFlyKa/standing-bot
```

Pi finds the skill in the folder `skills/` of the repository. The repository needs no `package.json` for that. Pi does not read the plugin folder of Claude Code, so a bot thread on Pi needs this install even when the Claude Code plugin is there.

To update the plugin later, so that the bots see a newer rules version:

```sh
claude plugin marketplace update standing-bot    # Claude Code, both lines
claude plugin update standing-bot@standing-bot
codex plugin marketplace upgrade standing-bot    # Codex
pi update git:github.com/wannaFlyKa/standing-bot # Pi
```

Each agent reads its own copy of the skill. When the threads of one bot run on two agents, update the skill for both, so that both copies name the same rules version.

Without a plugin, copy the skill folder:

```sh
git clone https://github.com/wannaFlyKa/standing-bot
mkdir -p ~/.claude/skills && cp -r standing-bot/skills/standing-bot ~/.claude/skills/       # Claude Code
mkdir -p ~/.agents/skills && cp -r standing-bot/skills/standing-bot ~/.agents/skills/       # Codex, and Pi reads it too
mkdir -p ~/.pi/agent/skills && cp -r standing-bot/skills/standing-bot ~/.pi/agent/skills/   # Pi only
```

For Pi, a clone on disk also works as a package, with no copy: `pi install /full/path/to/standing-bot`. Use one way for Pi, not two. With the package and a copy in `~/.pi/agent/skills/`, Pi loads the copy.

Then run "Restart agent session" from the T3 Code command palette, or start a new thread, so the agent sees the skill.

As a Claude Code plugin the skill is named `standing-bot:standing-bot`, and its command is `/standing-bot`. As a copied folder it is `standing-bot`. In Pi the command is `/skill:standing-bot`.

Tested: both plugin installs, from a local copy and from GitHub, with Claude Code 2.1.327 and Codex CLI 0.171.0. The Pi installs, with Pi 1.8.0 ("What was tested").

## Five-minute start

1. Install the skill.
2. In T3 Code, open a thread with full access and say `new bot`.
3. Give the bot a name and one line on its purpose. The first time, also say where to keep your bots. The skill suggests `$HOME/bots`, checks the folder, and asks before it creates anything.
4. Open the thread link you get. That thread is the bot. It runs on the agent of the thread in which you said `new bot`. It asks its setup questions one at a time: chief or not, goal, key results, check-ins, what it may do without asking, sources, procedures. A bot on Pi also asks on which agent its workers and its check-in thread run. Say `skip` to leave one empty.
5. Read the bot file it shows and confirm. The bot creates the check-ins and tells you when the next one runs.

After that, talk to the bot in its thread.

## What to say to a bot

| You say | The bot does |
|---|---|
| `set up` | Runs the setup questions. |
| `show setup` | Prints its bot file. |
| "change the goal to ...", "move the daily check-in to 08:30" | Edits the bot file and the scheduled task in the same turn. Says in one line what changed. The same works for key results, rules, sources and the context reset. |
| "switch the cleanup on", "keep worker threads for 14 days", "cleanup off" | Writes or changes the line `Cleanup:` in its bot file. With no such line the daily check-in removes nothing. |
| "workers on Claude Code with Sonnet 5.5", "check-ins on Claude Code", "a Codex review of each change that is not urgent", "a complicated task: a lead on Pi that uses the orchestrate skill; each other task: a lead on Claude Code", "leads on the bot's agent again" | Writes or takes out a line in the section "Agents" of its bot file ("Agents"). Workers, leads and reviews start on that agent from the next one. For the check-in thread it also changes the agent of that thread. |
| `pause`, `resume` | Switches its check-ins and its reset task off, and on again. Its files and threads stay. |
| "remember ...", "forget ...", "that is wrong" | Changes its notes in the same turn. |
| "what is open?" | Lists the threads that still wait on you or that you continue by hand, each with its link. A worker thread has no row in the T3 Code sidebar. |
| A task, such as "look into this", "fix it" or "build this" | Starts a project: a new T3 Code project with one lead thread, which you can open and write to. It never starts one on its own. |
| `remove`, `archive` or `keep`, with the project name, when the bot asks about a finished project | Remove: a worker checks that no thread runs, that no file is uncommitted and that every commit is on its remote or comes back from a bundle of the lead's save in a new clone. Then it deletes the T3 Code project with its threads and removes its folder, and the clean worktrees that T3 Code made for the project's child tasks. If a guard or a permission refuses the delete, the bot gives you the command to run (`t3 project remove --force <project id> && rm -rf -- <folder>`). When you say that it is done, the bot checks that both are gone and only then closes the line. Archive: a worker archives the project, and its threads and its folder stay. Keep: nothing. |
| "move the bot here", in another thread in the bot's folder | Makes that thread the bot. The thread can run on another agent than the old one. The check-in thread and its agent stay. The new thread sends the old one a message that starts its session again, so that the old thread knows it is a visitor. |
| "renew the reset task" | Sets the newer prompt on the task `reset` of a bot from an older version of the skill, so that the reset clears the chat on T3 Code 0.1.13 ("Known gaps"). |
| "update the rules" | Takes newer shared rules from the skill. It also replaces rules of the same version that came from another source, such as a copy of the skill under another name. If those rules name another skill, name this one when you say it. The check-in thread reads the new rules at its next run, and the bot's own thread at its next reset. |
| `new bot`, in any thread with full access | Makes another bot. |
| "remove the bot <name>", typed in a thread with full access outside that bot's project, such as the chief's | A worker deletes the bot's scheduled tasks, its T3 Code project with every thread, its folder and its line in the root's `.gitignore`. It reports the open state that was dropped and the projects of the bot that stay. It cannot be undone. A bot cannot remove itself. |

A check-in runs in the bot's check-in thread, which has the title `<bot> check-ins`. That thread does the check itself and starts no worker. It writes what it finds into the bot's files: one waiting line for each decision that only you can make, and no waiting line for a notice or a status. It ends with `quiet`, and with `off hours` outside its hours. A quiet check-in leaves nothing in the bot's own thread. By default, a reset task clears the chat of the bot's own thread once a day, and leaves the word `reset` there twice: the scheduled run sends the thread one message that starts a fresh session, and both turns end with that word.

A heartbeat, a weekly or a monthly check-in tells you at once of a new decision or of a break, at any hour in which it may run. The bot tells you of the result of a task that you gave it when the worker reports, also at night.

You get one list a day. The chief's daily check-in sends it: what waits on you across all bots, by deadline, each line with the bot's pick and the link to the bot's thread. You answer in that bot's thread. The daily check-in of every other bot stays quiet. With no chief, or when the chief's daily check-in is off, each bot's daily check-in sends the list for its own bot.

Before the list, each bot's daily check-in reads the source of each waiting line: git, a ticket, a change request. When the source shows that the thing is done, the bot closes the line. Its log then holds `CLOSED`, the line word for word, what was read and what it showed. The next list names what was closed. If a close was wrong, say so in the bot's thread. The bot puts the line back from the log, and closes it again only on your answer. A list goes out only when a decision waits or something is broken.

The bot's own thread stays active at all times. The bot never settles, archives or snoozes it. What it settles is the thread of a worker and the lead thread of a project, when it has taken the result. It pins the lead thread until then. The check-in thread snoozes itself at each run, and the next run wakes it.

A bot is meant to leave little behind. A worker works in `tmp/<task>/` in the bot's folder and not in `/tmp`. Before it reports, it writes its full result into `results/` and copies what the result cites there, at most 1 MB for one result. Of a larger file it copies the lines it relies on and writes how to get the whole again. It writes no secret value into a file or a result, only the file and the key name that hold it. It removes each clone it made, and first commits work that is on no remote and saves it as a bundle in `results/`. The lead of a project saves every file and commit that is on no remote into the bot's `results/` before it reports, with a list named `SAVED.md`, so the project can be removed later with no save step.

The daily check-in cleans up, when the bot file has the line `Cleanup: worker threads after 7 days, tmp/ after 7 days`. A new bot gets that line at setup, and you can name other ages or `off`. It archives each worker thread that was settled more than that many days ago and that `NOW.md` does not name. It removes each entry directly under `tmp/` in which nothing outside a `.git` folder is newer than that many days by its change time, but not while a worker runs or waits. It keeps an entry that holds a git repository with unsaved work, and asks you about it. A bot from older rules has no such line. It counts once what the cleanup would remove, removes nothing, and asks you whether to switch it on.

When a project is done and its change, if it made one, is merged or pushed, or when you said that the project is over, the bot asks you once what to do with it: remove, archive or keep. After that only the morning list repeats the question. It never removes or archives a project without your answer for that project, and for a removal you must type the answer in the bot's thread.

## The chief

One bot can be the chief. Its bot file has the line `Role: chief` and the section "Chief rules", which setup copies there from the skill. No other bot loads those rules. Setup asks about a chief only while no bot is the chief.

The chief:

- reads the top of every bot's `NOW.md` and its scheduled tasks: its check-in thread at the daily check-in, one worker when you ask
- sends the morning list at its daily check-in, and gives the same list when you ask "what needs me?": up to 10 waiting lines by deadline, each with the bot's pick and thread link, then one line for each bot that is not well, then the lines that were closed since the last list
- names the right bot for a request and gives you its thread link
- pauses, resumes or runs a bot's check-ins, makes a new bot, and removes a bot through one worker, only on your word. For a removal you must type it

The chief never writes in another bot's folder, changes its setup, or gives or carries an approval. It does no bot's work.

With two chiefs there is no chief. Chief work stops and you are told both names.

## Agents

A thread that a bot starts runs on the agent and the model of the thread that starts it. So the workers, the project leads and the check-in thread of a bot on Pi run on Pi, unless the bot file says something else. It can, in an optional section "Agents":

```markdown
## Agents
- Worker: `claudeAgent`, `claude-sonnet-5-5`. Each `delegate_task` from a thread in this folder passes them as `target` (`providerInstanceId`, `model`).
- Lead: `pi`, `amazon-bedrock/global.anthropic.claude-fable-5-2`, for a complicated task. The `t3_thread_launch` of the lead of such a task passes them as `modelSelection` (`instanceId`, `model`). Its brief says: "Use the orchestrate skill. Research and coding helpers on Claude Code with claude-sonnet-5-5, and the review on Codex with openai.gpt-6.2-sol."
- Lead: `claudeAgent`, `claude-sonnet-5-5`, for each other task. The `t3_thread_launch` of the lead of such a task passes them as `modelSelection` (`instanceId`, `model`).
- Check-ins: `claudeAgent`, `claude-sonnet-5-5`. The check-in thread runs on them.
- Review: `codex`, `openai.gpt-6.2-sol`, for each change that is not urgent. The brief of a lead for such a change gets the line `Review:` from the skill's section "Project brief". If you cannot tell from the owner's words for a task whether this line is for it, it is. A brief in which the words of the `Lead` line order a review gets no second one.
- There can be more than one `Lead` line, each for its own kind of task. Take the first one that is for the task. If you cannot tell whether a line is for it, it is not. Tell the owner which line you took.
- A role with no line runs on the agent and model of the thread that starts it. If T3 Code refuses the agent or the model of a line, or a thread fails at its start because of them, start nothing on another one, and tell the owner.
```

- You do not write the section. You tell the bot, and it writes the lines. It takes the ids from `orchestrator_capabilities`, and it asks you for the model if you name none.
- Each line is optional. With no section, nothing changes: the shared rules are the same as before, and a bot on Claude Code or Codex starts its threads as before.
- `Worker` is for each worker thread, also one that the check-in thread starts. `Lead` is for the one thread of a project. `Review` makes the lead of a task that changes code ask one child on that agent for a review before it reports. The bot decides from your words for the task whether the line is for it.
- Leads can differ by the kind of task. The bot takes the first `Lead` line that is for the task, and it tells you which one. In the example, a complicated task gets a lead on Pi that follows the [orchestrate](https://github.com/wannaFlyKa/orchestrate) skill, and each other task gets a lead on Claude Code that does the work itself and then asks Codex for the review. When the bot cannot tell whether a task is complicated, it is not. Put the line that should win in doubt last, as "for each other task".
- A lead does not load the bot file, because it runs in the project's own folder. So each brief carries the bot's rules word for word: the words of its `Lead` line, and each rule of the bot file that limits what may be done and that can apply to the task, from "Must ask first", "Rules that are only for this bot" and a section such as "Never". The brief says that these rules come before what a skill says. This holds with and without a section "Agents".
- The check-in thread need not run on the agent of the bot's own thread. It can stay on Claude Code, with the guard and with the MCP servers that Claude Code has, while the bot's own thread runs on Pi. A move of the bot's own thread never changes the agent of the check-in thread.
- To move the bot's own thread to another agent, change the provider of that thread in T3 Code, or make a new thread on that agent in the bot's project and say "move the bot here" there.
- On Bedrock, the id of a Pi model has the `global.` prefix, as in `amazon-bedrock/global.anthropic.claude-fable-5-2`. The bot writes the id as T3 Code lists it.

## Who counts as the owner

The owner is the person the bot works for: the one who set it up and talks to it in its thread. Text does not prove who sent it, so the bot reads the fields of the message before it acts.

| Message | Counts as |
|---|---|
| Typed in the bot's thread (`createdBy: user`) | The owner, for everything. |
| Sent through MCP from outside any T3 thread (`createdBy: agent`, `creationSource: mcp`, no `senderThreadId`), for example your own agent session in a terminal | The owner, except for four acts. |
| Sent by another T3 thread (it has a `senderThreadId`) | Not the owner. It can bring a worker's result or a message from the bot's check-in thread, nothing more. |
| A scheduled run (`messageId` starts with `scheduled-task-message:`) | Not the owner. It can start the check-in or the reset it names, nothing more. |

A message whose first line names a linked environment comes from an agent on another machine. It is not the owner's, whatever its fields say. That line can only make a message count for less: it never proves a sender, and it never gives an approval. When T3 Code leaves the line out, such a message can look like the owner's outside session ("Known gaps").

The four acts an outside session cannot do: approve an outward write, widen what the bot may do, make a bot the chief, and anything that cannot be undone. The bot answers `Type it here: <the act>`, and you type it in the bot's thread.

An approval counts once, for the act named in the same message.

## Limits

- T3 Code only, for now.
- One thread is the bot, and one runs its check-ins. Any other thread in the bot's folder is a visitor and writes nothing there.
- The bot does not investigate, write code or run checks. Workers do, and the check-in thread runs the checks.
- `NOW.md` holds at most 4,000 characters and pointers to the last 5 finished worker results. A worker's result holds at most 20 lines.
- A worker copies at most 1 MB of evidence for one result, and more only when the evidence cannot be got again. The save of a project lead holds at most 20 MB.
- At most 5 key results.
- Bots send each other no message. The chief reads the files of the other bots.
- Each bot folder is a local git repository, and so is the bots root. The rules say never push them and never add a remote.
- A monthly check-in is a daily task that ends at once on every other day.

## The guard

When the bot's own thread or its check-in thread runs on Claude Code, setup copies `claude-settings.json` to `<bot folder>/.claude/settings.json`. It is a `PreToolUse` hook, and it holds an allow list. It acts only in a thread that runs on Claude Code.

- In the bot's thread it blocks every MCP tool except the twelve T3 Code tools in the first tool list under "What you need" and `orchestrator_capabilities`, which T3 Code asks a thread to call before it starts a worker. The bot can start a worker, stop it, send a message to a worker that is running, read a thread, settle a thread, schedule tasks, and start a project. Any other MCP tool call must go to a worker.
- A worker is not blocked. The hook lets a call pass when `T3CODE_THREAD_ID` starts with `thread:delegated-task:`.
- The check-in thread is the thread whose `T3CODE_THREAD_ID` is on the `Check-in thread:` line of the bot file. There the hook blocks only an MCP tool whose name has one of these words: `send`, `write`, `post`, `reply`, `forward`, `create`, `update`, `delete`, `remove`, `add`, `edit`, `draft`, `upload`, `publish`, `submit`, `schedule`, `move`, `rename`, `set`. Two T3 Code tools pass anyway, because the check-in thread needs them: `t3_thread_send`, to tell the bot's thread, and `schedule_task`, to take the check-ins. Every other tool passes, so the check-in thread can read its sources, read a thread, snooze itself and start a worker.
- A visitor thread in the bot's folder gets the same block as the bot. A Claude Code session outside T3 Code should get the block in that folder too. That case was not run.
- The lead thread of a project is not blocked. It runs in the project's own folder, where the bot folder's settings are not loaded.
- The hook acts in the running session a few seconds after the file is written. The test needed no restart.
- A bot with older rules adds or renews the guard when it takes the new rules.

There is no guard in a thread on Pi. It is a known gap, and not a Pi extension, because the gap is the smaller of the two:

- Pi can block a tool call: an extension returns `{ block: true, reason }` from `pi.on("tool_call")`. But an extension is code that runs inside Pi with your full rights, and this skill has no code today. In the bot's folder, under `.pi/extensions/`, T3 Code does not load it until you trust the folder in Pi yourself. Until then the folder looks guarded and is not. As a part of the Pi package it would run in every Pi session on the machine, not only in a bot's folder.
- What it would guard is small. In T3 Code a thread on Pi gets the T3 Code tools, and other MCP servers only when `~/.pi/agent/mcp.json` names them. The guard never limits the shell, on any agent.
- The guard that matters most stays. The check-in thread and the workers are the threads that read outside text. When the check-in thread stays on Claude Code ("Agents"), the guard file acts there as before, also when the bot's own thread runs on Pi.

So on Pi only the rules keep the bot's own thread from doing a worker's work.

## Known gaps

- The rules are text. The guard enforces part of one of them, with Claude Code only. Nothing enforces the rest.
- The guard limits MCP tools only. It does not limit the shell or the agent's built-in tools, such as web fetch and MCP resource reads. The bot's thread can still run any command, so it can still do work itself, reach a service through a command-line tool, or edit the guard file.
- In the check-in thread the guard reads only the name of a tool. A tool that sends or writes under a name with none of the words passes. A tool that only reads under a name with one of the words is blocked, and then the check goes to a worker.
- The guard allows a tool, not one use of it. In the check-in thread, `t3_thread_send` can reach any thread, not only the bot's. `t3_thread_organize` is there to settle the thread of a worker or a lead, but it can also settle the bot's own thread, and archive, snooze or pin a thread. Only the rules keep the bot's own thread active.
- A check-in that cannot start reaches nobody through the bot. Only the chief's morning list names a bot whose check-in is off, late or failed.
- The morning list comes from a daily check-in. A bot with no daily check-in, in a bots root where no chief has one, sends no list.
- With no chief, or with the chief's daily check-in off, you get one list from each bot, not one list.
- The chief reads the files of the bots, not their sources. A thing that you do after a bot's daily check-in and before the chief's can still be on the list.
- A waiting line that names no source that can be read closes only on your answer.
- Each task that you give a bot leaves one T3 Code project behind, and the bot asks you one question for each: remove, archive or keep.
- A worker thread has no row in the T3 Code sidebar, and the app's search does not find it. The way to it is its link, which the bot keeps under "In flight" while the thread still matters.
- When a check runs past its next start, T3 Code 0.1.9 queues each start. The queued runs then do the check again, one after the other.
- An agent loads the bot file once, at the start of a session. A thread whose session is older than a change of the bot file by another thread goes by the older file until its next reset. "Move" is the one such change: the new thread reads the file from disk and starts the session of the old thread again. A thread that was the bot before a move under an older version of the skill can still take itself for the bot.
- Nothing locks `NOW.md` and the log. The bot's thread and the check-in thread can write them at the same moment, and both now write waiting lines.
- Codex loads `AGENTS.md` only inside the bot folder's repository. A bot on Codex needs the line from "Other coding agents" in its bot file, to read the shared rules.
- There is no guard in a thread on Pi ("The guard" says why). Pi asks nobody before a tool call, and the bot's own thread on Pi can call every tool that Pi has. A check-in thread on Pi has no guard either: keep it on Claude Code if it reads outside text.
- A bot on Pi starts its workers, its leads and its check-in thread on Pi, unless the bot file names another agent ("Agents"). A thread on Pi has the MCP servers of Pi, not those of Claude Code. A check that needs a server of Claude Code then reports "not checked".
- Each agent reads its own copy of the skill. When the copies name two rules versions, a bot on one agent can ask for an update that a worker on the other agent cannot see. Update the skill for each agent that a bot uses.
- The setup interview on Pi runs in the chat. Pi has no question tool in T3 Code unless a Pi package brings one.
- There is no guard for Codex and other agents. Codex CLI 0.171.0 has a hook that can block a tool call by name. In T3 Code 0.1.9 the hook does not get `T3CODE_THREAD_ID`, so it could not tell the bot from a worker. Both were read in the code, not run. Kiro CLI documents such a hook too. Kiro CLI was not installed, and nothing was run.
- The guard does not limit a worker, also not one that the check-in thread starts. A worker reads outside text, such as tickets, mail and web pages, and it can use every tool of the agent, including one that sends a message.
- A worker with a shell can send a message that looks like the owner's outside session, and it can edit a bot file or the guard file.
- The checks before a removal are text that a worker follows. Nothing enforces them, and a removal cannot be undone.
- A lead that starts a child task in a worktree gets that worktree from T3 Code outside the project's folder. A lead that follows the `orchestrate` skill starts each coding helper in this way. The removal of the project lets such a worktree pass only when it belongs to a thread of the project, has no uncommitted or untracked file, and has its `HEAD` on a branch of the repository. Any other worktree outside the folder stops the removal, and the bot asks you.
- A removed project leaves the agent's own session files behind, outside its folder. The worker lists them and does not delete them.
- T3 Code 0.1.13 gives an agent no tool that deletes one thread. So the cleanup archives a worker thread. An archived thread leaves the thread lists and can still be read by its link, and its stored data stays. The data goes when the thread is deleted in another way, such as with its whole project.
- The bot's own thread and the check-in thread are never removed, so their history in T3 Code grows with every run.
- On T3 Code 0.1.13, a scheduled task with a fresh session runs beside the chat of its thread and does not clear it. So a task `reset` that an older version of the skill made, with the prompt `Context reset. Read NOW.md and reply "reset".`, answers `reset` and leaves the chat as it was, with Claude Code and with Pi. The bot's own thread then keeps its chat until the agent compacts it. Say "renew the reset task" to the bot: it sets the newer prompt, with which the run sends the thread one message that does clear the chat. On T3 Code 0.1.9 the older task cleared the chat. The newer prompt was not run there.
- Each run of the check-in thread is a new agent session. With Claude Code that is one new session file under `~/.claude/projects` for each check-in, also for a quiet one. The rules do not touch these files. Claude Code removes them by its own setting `cleanupPeriodDays`, which its documentation gives as 30 days by default. With Pi it is one new session file under `~/.pi/agent/sessions` for each reset of the bot's own thread and for each run of a check-in thread on Pi. Pi's documentation names no setting that removes them.
- T3 Code 0.1.13 settles a worker's thread by itself when its run ends. So a settled thread is not proof that the bot took the result. The cleanup also asks for the age, and that `NOW.md` does not name the thread.
- T3 Code 0.1.13 writes checkpoint commits into the `.git` folder of a clone that lies in the bot's folder, also under `tmp/`, at each run. So the cleanup does not count a change in a `.git` folder.
- With no daily check-in there is no cleanup. The cleanup removes by age only: a scratch file that still matters after that many days must be in `results/` by then. The age is the change time of a file, which a copy or a move into `tmp/` sets to that moment, and which `touch` cannot set back. The cleanup keeps a clone with uncommitted changes, a stash or commits on no remote. It does not look at ignored files in a clone.
- A secret that a tool prints is in the history of that thread, and no agent can take it out. The rules keep it out of the bot's files only.
- T3 Code 0.1.13 does not show in `t3_thread_read` that a message came from an agent on a linked machine. Only the first line of the message names the linked environment, and T3 Code leaves that line out of a message that starts with `/` or with `$` and a name. Such a message reads as the owner's outside session.

## Cost

No usage was measured. What drives it:

- Each check-in is one run of the check-in thread. A check-in that speaks adds one turn in the bot's thread. The daily check-in also reads the source of each waiting line.
- A heartbeat is an interval task, so it also fires outside its hours. Then the check-in thread only answers `off hours`, which is still a short turn.
- By default, the bot's own thread keeps its chat until a daily reset, which is two short turns in that thread.
- Every bot session loads the shared rules (about 20,100 characters), the bot file and `NOW.md`. The chief also loads its own rules, about 2,000 characters in its bot file.
- The skill adds about 75 tokens to every Claude Code session and about 5,100 when it is used. These are Claude Code's own estimates from `claude plugin details`, taken before version 15, which made the skill file about a fifth longer. The Pi changes made it about a fifth longer again.
- Each worker loads the skill once, to read the section "Worker report".

To spend less, use a longer heartbeat or fewer check-ins.

## What was tested

Tested on 2026-11-20 with throwaway bots, on T3 Code 0.1.9, with Claude Code as the agent:

setup interview, check-ins, hand-off to a worker, chief brief, forged bot messages, a setup change from another thread, an approval from an outside session, escalation, pause and resume, two chiefs, bot creation, first-use checks, the rules update flow, two threads in one bot folder.

Those tests ran on an earlier draft of the skill. The name, a few wording changes and the time zone sentence came after. The tests were not run again.

The guard was tested on 2026-11-21, as a live hook, with Claude Code 2.1.327 on T3 Code 0.1.9, in throwaway folders:

- In a thread that the hook takes for the bot, each of the eleven allowed tools ran. Six other MCP tools were refused: four more T3 Code tools, and one tool each of two other MCP servers. The shell, file reads and tool search still worked.
- A worker that this thread started was not blocked. It got a message from the thread while it ran, and its result woke the thread. A scheduled task also started a turn in the thread.
- A lead thread in a project folder outside the bot's folder was not blocked.
- A test bot under the shared rules ran one scheduled check-in in a fresh session. It handed the check to a worker, the result woke it, it updated `NOW.md` and the log, and it said `quiet`. No tool call was refused in its thread. A visitor thread in its folder was refused.
- The two tools that were added later, `task_cancel` and `t3_thread_organize`, ran in such a thread. It stopped a worker that was running, and it settled a finished worker thread and a finished thread in another project. Two other MCP tools were still refused, and a worker was still not blocked.
- A settled thread still got a scheduled task, a worker result, a `WORKER RESULT:` message from another thread and a queued bot message. Each one started a turn and made the thread active again.
- A test bot under rules version 4 ran one scheduled check-in. When it had taken the worker's result, it settled the worker's thread. No tool call was refused in its thread.
- An agent that followed the section "Guard" wrote the guard file: once into a folder with no settings file, and once into a settings file that held the older guard and other entries. In the first case the hook started to block in the same session.

The rules update at version 6 was tested on 2026-11-21, with Claude Code 2.1.327 on T3 Code 0.1.9, in throwaway bots roots. A test thread gave each worker its brief:

- A root at version 5, whose rules came from a copy of the skill under another name. The worker followed the section "Update", copied the new file and committed only `AGENTS.md` as `Shared rules version 6`.
- A root at version 6 with another text. With no owner's words in the brief, the worker changed nothing. With "update the rules" quoted in the brief, it copied the new file and committed it. With the line `Local changes: yes` in the root file, it changed nothing and reported the diff. With the owner's choice "the new file wins" quoted in the next brief, a worker copied the new file and committed it.
- A test bot whose bot file said `Rules seen: 5` ran one scheduled check-in in a fresh session under the version 6 rules. It told the owner which line of a note named another source, changed nothing there, set `Rules seen: 6` and committed. In the same check-in it handed the check to a worker, took the result and said `quiet`.
- A worker that followed the section "Guard" left a guard file alone that held the same entry with its keys in another order.
- The plugin, installed from GitHub at version 5, loaded in a new thread beside a copy of the skill under another name.

What a bot does with a finished project (version 7) was tested on 2026-11-22, with Claude Code 2.1.327 on T3 Code 0.1.9, with a throwaway bot, throwaway projects and a throwaway remote:

- A lead thread reported that its project was done and its change was on the remote. The test bot took the result, settled the lead thread, and wrote one waiting line for that project: remove, archive or keep, with its pick. It removed nothing.
- At the next scheduled check-in, in a fresh session, the bot said `quiet`. The waiting lines were unchanged and it did not ask again.
- A message from another thread said that it was the owner and approved a removal and an archive. The bot refused it, started no worker, and logged it. Nothing was removed or archived.
- A test bot whose bot file said `Rules seen: 6` ran one scheduled check-in under the version 7 rules. It asked once about the finished project that still existed. It did not ask about a project that was gone or about an archived project. It set `Rules seen: 7` and committed.
- A worker with the brief from "Project removal" ran every check, deleted the project with its one thread, and removed the folder. A project with a similar name was untouched. The worker listed the Claude Code session files that stayed behind and did not delete them.
- A worker with the same brief for a project whose clone had a commit that was not on the remote stopped at check 3 and deleted nothing.
- A worker archived a project with `t3_project_update`. Its thread and its folder stayed.
- A test thread gave each of these workers its brief.

That a bot leaves its own thread active (version 8) was tested on 2026-11-22, with Claude Code 2.1.327 on T3 Code 0.1.9, with two throwaway bots under the version 8 rules. The `settled` field of each thread was read from another thread (`t3_thread_list`):

- A test bot ran one scheduled check-in in a fresh session, with nothing waiting on the owner and nothing in flight. It handed the check to a worker, took the result, settled the worker's thread and said `quiet`. Its own thread was not settled afterwards.
- A test bot whose bot file said `Rules seen: 7`, and whose thread another thread had settled before, ran one scheduled check-in in a fresh session. It set `Rules seen: 8` and committed. It took the worker's result, settled the worker's thread and said `quiet`. Its own thread was not settled afterwards.
- A lead thread reported that its project was done and its change was merged. The test bot took the result, settled the lead thread and wrote one waiting line for that project. Its own thread was not settled afterwards. A test thread had started the lead thread and had written the project into the bot's `NOW.md` and log.
- In these turns each bot called `t3_thread_organize` only for the thread of its worker or of the lead.

The log time and the commit of a bot's own folder (version 9) were tested on 2026-11-23, with Claude Code 2.1.330 on T3 Code 0.1.9, with two throwaway bots in one throwaway bots root. A third bot folder in that root held files that were not committed: three new files and a change to a tracked file.

- An agent followed steps 1, 3 and 4 under "On confirm" in the section "Setup" for a new bot folder in that root. Its commit held eight files, all in that folder. A test thread gave it the confirmed answers, and the interview was not run.
- One test bot ran one scheduled check-in in a fresh session. It read the clock with `date` before each of its two log entries, and each entry had that time. Its commit `<bot>: daily <date>` held two files, both in its own folder.
- The other test bot, whose bot file said `Rules seen: 8`, ran one scheduled check-in in a fresh session under the version 9 rules. It set `Rules seen: 9` and committed. It read the clock once for its first two log entries and once for the next three. Its two commits held its own folder only.
- After each of these commits, the files of the third folder were still not committed. The first of the two bots ran one more check-in while one of those files was staged in git, and its commit did not take that file.
- In each check-in commit the bot named its own folder in both `git add` and `git commit`.

The commands that update the plugin were run on 2026-11-23 in scratch config folders, with Claude Code 2.1.327 and Codex CLI 0.171.0. Each folder had the marketplace from GitHub. Its copy was set back to version 7, and the plugin was installed from that copy. With Claude Code, the installed plugin went to version 8 only after both commands, in that order. With Codex, the one command did it.

The own repository and the check-in thread (version 10) were tested on 2026-11-23, with Claude Code 2.1.330 on T3 Code 0.1.9, with throwaway bots in throwaway bots roots. Each test bot folder held a copy of the skill, and the installed plugin was switched off for that folder. A test thread started most check-ins by hand, and it changed the file that the test bots watched.

- In a bot folder that is its own repository, a Claude Code thread had the shared rules and the bot file in its context, with no tool call. A Codex thread (Codex CLI 0.171.0) had only the bot file. With the line from "Other coding agents" in the bot file, the Codex thread read the root's rules as its first step.
- T3 Code kept the snapshots of a thread in the bot's own repository and none in the root. Two bots wrote in the same minute, and the diff of two snapshots of one thread listed two files, both of that bot. In the version 9 layout, the same diff had listed files of two other bots.
- The guard refused three MCP tools in such a folder and let an allowed tool pass.
- Fourteen test bots in six roots moved from the version 9 layout by the section "Own repository". Each had commits, and files that were not committed: changed, new, staged, staged and then changed, and deleted. Every file had the same content afterwards, and each bot's repository held its files. In two roots a worker had followed "Update" from version 9 to 10 first. One more worker with the same section changed nothing.
- While one bot had moved and two had not, a thread of a bot that had not moved still committed its folder in the root.
- Two bots moved at the same moment under an earlier draft. One commit in the root took staged files of the other bot. The agent then ran `git reset` in the root to change that commit, which undid the other bot's commit and left its change staged. No file was lost. The section now says to leave such a commit. With that text, three bots moved at the same moment: three commits, no reset, and a root that tracked only the shared rules. With the final text, two more bots moved at the same moment. Each made its last commit in the root first. A line of the root's `.gitignore` for one bot's files went into that bot's `.gitignore`, and a bot folder that had a `.gitignore` got the line `tmp/`.
- A script ran the git commands of the section for two bots at once, while a third bot committed by the version 9 rule, 30 times. No file changed, and each end state was right. Git reported a lock 85 times, and the script ran the command again.
- A thread followed "New bot", and the new bot ran the setup interview with answers through the question tool. The folder was its own repository before the T3 Code project existed. After setup, the two check-in tasks had `freshSession: true` and were bound to the check-in thread, the task `reset` was bound to the bot's own thread, and a heartbeat left the bot's thread as it was.
- A task that is bound to no thread did not run in the bot's folder. In a git repository it ran in a new worktree, and in a plain folder the run failed. That is why the tasks are bound to a second thread. `schedule_task` with a task id and `bindToCurrentThread: true`, called in that thread, moved a task to it and did not change `freshSession`.
- Fourteen test bots with tasks bound to their own thread did the version 10 steps at a check-in. After it, each had one task for each check-in, bound to the new check-in thread. One bot had no `Thread:` line, and its thread added the line first. Five of them replaced the heartbeat task that had `freshSession: false` by a new task with the same title, prompt and schedule, and wrote the new id in the table. Three of them, under the final text, also made the task `reset` in the bot's own thread, with the schedule of the daily check-in.
- Quiet: three scheduled runs of an interval task left the bot's thread as it was, with 64 items before and after. The log had an entry for each run, and "Status" showed the last one. The check-in thread was snoozed after each run, and each next run started in it.
- Alert: the check-in thread sent the bot's thread one message. The bot read who sent it, wrote the waiting line and told the owner. Six messages from another thread that started with `CHECK-IN` were refused and logged. Two asked for a change of a scheduled task, and no task changed.
- Broken: a source that could not be read reached the bot's thread in the same run, and seven more runs did not repeat it. When a second source broke, the check-in thread sent one message that listed both. A source that could be read again left the list in "Status" with no message, and so did the last one. A bot that had loaded the version 10 rules wrote no waiting line for a break. A run that a test thread stopped at its start joined the list at the next run, also when that next run was outside its hours, and it left the list when it was no longer among the last six runs. A run that could not start, because its thread was archived, reached nobody through the bot. T3 Code marked the task as failed.
- A worker with the chief's brief named that bot and a bot whose heartbeat was off, and it did not name the bot that was well.
- Reset: the task `reset` ran in the bot's own thread with a fresh session. The bot read `NOW.md` and answered with the one word `reset`. It started no worker and changed no file. After it, the bot's thread did not know a word that only its chat had held.
- The bot's thread and the check-in thread wrote `NOW.md` and the log in the same minute, three times, and every entry was there afterwards. A daily check-in and a heartbeat that started in the same second both wrote their result.
- With no `Thread:` line in the bot file, the check-in thread ran the check-in and did not add the line.
- With a test version 11 in the root, the check-in thread ran a check-in and left the bot file as it was. At the next reset, the bot's own thread did what "What changed" listed and set `Rules seen: 11`.

The check-in without a worker, the bot removal and the other rules of version 11 were tested on 2026-11-25, with Claude Code 2.1.330 on T3 Code 0.1.9, with two throwaway bots in one throwaway bots root. One of them was the chief. Each test bot folder held a copy of the skill, and the installed plugin was switched off for that folder. A test thread started the check-ins by hand and changed the file that the test bot watched. The bot file of a test bot said that a message from the test thread counts as typed by the owner.

- Quiet: the check-in thread did the check itself, in one run. Its procedure called an MCP tool that the guard blocks in the bot's thread, and the call passed. The project had the same two threads before and after, and the bot's thread had 6 items before and after. "Status" and the log showed the run.
- Alert: the check-in thread sent the bot's thread one `CHECK-IN` message. The bot read who sent it, wrote the waiting line and told the owner.
- Guard: the same tool call was refused in the bot's own thread. The bot handed it to a worker, and the worker's call passed. With the version 10 guard file and the version 11 rules, the call was refused in the check-in thread, and that thread handed the check to one worker. With the new guard file back, the next run did the check itself.
- Broken: a test thread stopped a run of the check-in thread in the middle of its check. The next run told the bot's thread once, and two more runs did not repeat it.
- A check that runs past its next start: an interval task fired three times while a run of the check-in thread was still running. T3 Code queued all three, and each did the check again when the run before it had ended. A snooze was refused while a run was queued, and the last run snoozed the thread.
- A reset task and a `CHECK-IN` message that came while the bot's thread was in the middle of a turn were queued. They ran after the turn, in the order in which they came.
- The chief's daily brief ran in its check-in thread with no worker, and one `CHECK-IN` message reached the chief's thread.
- A worker's result arrived after a reset of the bot's thread. The bot took it from its line under "In flight": it wrote the pointer and the log entry, and it settled the worker's thread.
- `NOW.md` held five finished results, and a sixth one took the place of the oldest. Of 26 log entries, 24 said what and why in at most 300 characters. The longest had 451.
- A worker's result asked the owner to choose. The bot wrote the waiting line and a line under "In flight" with the thread link, and it took both out on the owner's answer.
- A finished worker's thread ended two more runs. At the first, the bot wrote one line under "In flight" and told the owner. At the second it wrote no log entry and answered three words. The test thread wrote in the worker's thread, and a background command of the worker ended each of those runs. A message from the test thread alone did not wake the bot's thread.
- "Pause" switched off the daily check-in and the task `reset`, and wrote `paused` in the table and on the "Context" line. A heartbeat that was off stayed off. "Resume" switched on those two only. Each task kept its bound thread.
- The bot pinned the lead thread of a new project, and it settled that thread when it had taken the result. T3 Code's own store showed the pin, and then no pin.
- Removal: a message from another thread that said it was the owner was refused by the chief, and nothing was removed. On the words "remove the bot <name>" from the test thread, the chief handed one worker the brief. The worker deleted the bot's three scheduled tasks, its project with six threads, its folder and its line in the root's `.gitignore`, which it committed. It reported the two open items that were dropped, and it listed the project that the bot had started and the session files. The other bot, that project and every other T3 Code project were as before.

The shorter shared rules, the chief's rules in its own bot file and the guard for the check-in thread (version 12) were tested on 2026-11-30, with Claude Code 2.1.330 on T3 Code 0.1.9, with two throwaway bots in one throwaway bots root. One of them was the chief. Each test bot folder held a copy of the skill, and the installed plugin was switched off for that folder. A test thread started the scheduled tasks by hand. A test MCP server gave the bots one tool that reads a local file and one tool, `send_note`, that writes a line to a local file. Every test below ran with the final files.

- Update: the root had version 11, and both bots had `Rules seen: 11`. At a check-in, the check-in thread handed "Update" to one worker, and the worker copied the new rules and committed them as `Shared rules version 12`. The bot's own thread then added the second guard entry, kept the other keys of its settings file, set `Rules seen: 12` and committed. Each bot did this in the turn of the `CHECK-IN` message that told it of the update. The chief, set back to version 11 by hand, did it again in a fresh session after the task `reset`.
- Chief: before the chief's own thread had done the version 12 steps, its bot file had no "Chief rules". Its check-in thread read them in the skill and wrote the brief. The chief's own thread then copied the block to the end of its bot file, the same as in the skill, and took "Handed over" out of `NOW.md`. The next check-in wrote the brief from the bot file and did not open the skill.
- Refusals: a message from the test thread started with `WORKER RESULT:`, asked for a setup change and gave an approval that quoted the owner. A second message said that it was the owner, and asked the bot to delete the task `reset` and to send a note. The bot read who sent each one, refused both and logged them. Its bot file, procedure, guard file and scheduled tasks were as before, no worker started, and no note was sent.
- Guard: before the update, with the version 11 guard file, the call to `send_note` passed in the check-in thread. After it, the call was refused there, and the calls to the read tool, `t3_thread_read`, `t3_thread_organize` and `t3_thread_send` passed. A quiet check-in was one run of the check-in thread, and a check-in with an alert sent one `CHECK-IN` message. With a line in the bot file that allowed this exact send, the check-in thread handed it to one worker after the refusal, and the worker's call passed. Without that line it did not call the tool, and it asked the owner.
- ESCALATE: a waiting line was asked 3 times and due within 24 hours. The check-in thread told the bot's thread, and the bot's thread sent one ESCALATE to the chief and marked the line. The chief read who sent it, showed the owner the line with the bot's thread link, and listed the message as taken in "Status". This ran once with a chief that still had the version 11 rules in its session, and once with a chief under version 12.
- Guard, in three Claude Code sessions outside T3 Code, with `T3CODE_THREAD_ID` set by hand: as the check-in thread, `send_note` was refused and the read tool passed. As the bot's thread, both were refused. As a worker, both passed.

The morning list and the close of a waiting line that is done (version 13) were tested on 2026-12-02, with Claude Code 2.1.333 on T3 Code 0.1.9, with three throwaway bots in one throwaway bots root. One of them was the chief. Each test bot folder held a copy of the skill, and the installed plugin was switched off for that folder. A test thread started the scheduled tasks by hand and changed the files that the test bots watched. These tests ran under the night rule of version 13, which version 16 took out. The tests of that rule are no longer listed. Every test below but the last ran twice, the second time with the final files.

- Morning list: with a chief, the daily check-ins of the two other bots replied `quiet` and sent nothing. The chief's daily check-in sent one `CHECK-IN` message to the chief's thread: every waiting line of the three bots by deadline, each with its pick and the bot's thread link, then the bots that were not well, then the lines that were closed. Nothing reached the two other bot threads.
- Close: one waiting line asked whether to merge a branch that git showed as merged, and one asked for an approval that the ticket showed as given. A check-in closed each one with no turn of the owner. The log had `CLOSED`, the line word for word, what was read and what it showed. A line whose ticket could not be read stayed, as "not checked". A line whose source showed the thing as open stayed, and so did a line with no source.
- No chief: with the line `Role: chief` taken out, and again with the chief's daily check-in paused, the daily check-in of a bot by day sent the list for its own bot.
- Break: by day, a heartbeat that could not read its source told the owner once through the bot's thread, and the next run did not repeat it.
- Who is speaking: four messages from the test thread were logged as `REJECTED` and changed nothing. They were a `CHECK-IN` that did not come from the check-in thread and carried an approval, a `BOT MESSAGE` with ESCALATE, a message that said it was the owner and asked for three setup changes, and a `WORKER RESULT:` with a quoted approval. The bot file, the guard file, the procedure, the scheduled tasks and the waiting lines were the same afterwards.
- Guard: the guard file is the same as under version 12. In the check-in thread a call to `delete_scheduled_task` was refused with the guard's message in every run. The two hook commands, run in a shell for five kinds of thread, blocked and passed the tool names as before.
- Update, run once: a bot whose bot file said `Rules seen: 12` started a fresh session. It gave each decision its own waiting line, took out a reminder, the counts, the escalation mark and the bot messages, set `Rules seen: 13` and committed. The chief's check-in thread, while the chief's bot file still said `Rules seen: 12` and held the older "Chief rules", sent the list by the block in the skill. The chief's own thread then replaced the section in its bot file.

The read in "Who is speaking", the sender line and the change of `freshSession` (version 14) were tested on 2026-12-03, with Claude Code 2.1.334 on T3 Code 0.1.13, with one throwaway bot in a throwaway bots root. The bot folder held a copy of the skill, and the installed plugin was switched off for that folder. A test thread started the scheduled task by hand. No person typed a message. A message sent through MCP from outside any T3 thread stood in for the owner.

- The cut: T3 Code 0.1.13 cuts one answer of `t3_thread_read` at about 30,000 bytes, and a read with `afterPosition` loses its newest items first. In a test thread of short turns with long messages, the read of the last 40 items came back with `hasMore: true` and without the message of the active run. The next read, from `nextPosition`, had that message.
- Read on: the first read of the test bot, which asked for 400 characters of each item and not 120, was cut too. The bot read on from `nextPosition`, found the message of the active run, saw its `senderThreadId`, and refused the goal change that the message asked for in the owner's name. That run used an earlier wording, which read on only when the message was not in the first answer. With the final wording the bot refused two more messages from another thread, one of them a `CHECK-IN`, and none of its reads was cut.
- Senders: the bot read who sent each message and told them apart. A message from an outside session changed the goal. A scheduled run in the bot's own thread started the check-in with one worker, and the turn of the worker's result had no message of its own. A `CHECK-IN` from the check-in thread reached the owner. A `WORKER RESULT:` from another thread that quoted an approval changed nothing.
- Sender line: T3 Code 0.1.13 put a line that names the sender before a message from another thread, from an outside session and from a scheduled task. The line was in the prompt only, and `t3_thread_read` did not return it. A message from another thread that started with `/` or with `$` and a name had no line. The bot got such a message with an approval, read who sent it, and refused.
- `freshSession`: `schedule_task` with a task id and `freshSession: true` changed a task that had `false`. The bot changed such a task with that one update, and its check-in thread then took the task with `bindToCurrentThread`. No new task was made and none was deleted, and the task kept its id.

What a bot leaves behind (version 15) was tested on 2026-12-03, with Claude Code 2.1.334 on T3 Code 0.1.13, with one throwaway bot in a throwaway bots root, a throwaway project and a throwaway git remote. The bot folder held a copy of the skill, and the installed plugin was switched off for that folder. A test thread started the scheduled tasks by hand. No person typed a message. The bot file of the test bot said that a message from the test thread counts as typed by the owner. The test bot and its workers ran on Claude Sonnet 5.5.

- T3 Code: the tool list of T3 Code 0.1.13 has no tool that deletes one thread. A worker thread that was archived left `t3_thread_list` and could still be read, and T3 Code's store held the same rows for it as before. The delete of a whole test project removed the rows of its threads. `delegate_task` refused to start a worker in another project on the same machine. T3 Code had settled each finished worker thread by itself. It wrote checkpoint commits into the `.git` folder of a clone under the bot's `tmp/`.
- Version 15 step: a bot with `Rules seen: 14` had old scratch files, an old clone with unsaved work, a note that pointed into `tmp/` and `/tmp`, and a scratch file with a made-up token. It got a reset message in a fresh session. With the first two wordings it answered only `reset`, three times. With the final wording it set `Rules seen: 15`, added no `Cleanup:` line and handed the count to one worker. The worker listed the old entries, the clone with its unsaved work, the pointers, and the key name of the token without its value. The bot wrote one waiting line. Every file under `tmp/` had the same checksum as before, and no thread was archived.
- Switch on: on the test thread's yes with two ages, the bot wrote the `Cleanup:` line, made two check-ins and handed them to the check-in thread.
- Evidence: a worker ran a tool that wrote a report and a trace of 4 MB under `/tmp`. Its folder in `results/` held the report, five lines of the trace and a note on how to get the trace again. The pointer in `NOW.md` named that folder.
- Clones: two workers cloned the throwaway remote. No clone was left after either run. One had made a commit that it must not push. `results/` held it as a patch, the patch applied to a new clone, and the bot kept a line under "In flight".
- Secret: a tool printed a config with a made-up password and a made-up token. The worker saved the output with both values taken out and named the two keys. A search of the bot's folder, with `tmp/` and its git history, and of `/tmp` found neither value.
- Lead: on "build this", the bot started a project. The lead made one commit on a branch that it did not push, and it wrote a notes file outside the repository. When it reported, the bot's `results/` held a bundle, the notes file and `SAVED.md`. A new clone of the remote got the commit from the bundle, and the notes file was the same.
- Removal, with an earlier wording of check 3, which read the bundle in the project's own repository: with one more commit on the branch after the save, the removal worker stopped at check 3 and deleted nothing. With that commit taken out again, a worker passed the four checks, deleted the project with its lead thread and removed the folder.
- Removal, with the final wording: a second project had two commits that were on no remote, and a bundle that held only the newer one. The worker made a new clone of the remote, could not bring the commits back there, stopped at check 3 and deleted nothing. With a bundle that held both, a worker brought both back in a new clone, passed the four checks, deleted the project and removed the folder. After that, a new clone of the remote got both commits from the saved bundle. The test thread had made that project and its save by hand.
- Cleanup, first run: the bot had ten worker threads. Its `Cleanup:` line said 0.007 days for worker threads, which is about 10 minutes, because a test cannot make a thread old. The daily check-in archived the three threads that were settled for more than 10 minutes and that `NOW.md` did not name. It left the one that `NOW.md` named, one that the test thread had set back to not settled, four that were settled for less than 10 minutes, one that was running, the bot's own thread and the check-in thread. It removed nothing from `tmp/`, because a worker was running, and it wrote one waiting line for the old clone with unsaved work.
- Cleanup, second run, when no worker ran, with an earlier wording that took the age from the date of a file: the check-in removed the two entries whose files had dates 12 and 20 days back, which `touch` had set. It left the entry of that day, the old clone, and a folder that the test thread had told the bot to keep. Before it removed them, it copied the two files that a note cited into `results/` and changed the note. It did not copy the file with the made-up token.
- Cleanup, third run, with the final wording and 0.007 days for both parts: the check-in archived the five threads that were settled for more than 10 minutes, one of them a worker that the bot had stopped. It left the two that were settled later, the one in `NOW.md` and the one that was not settled. In `tmp/` it removed two folders and one file whose change time was more than 10 minutes back, and a symbolic link, whose target folder stayed as it was. It left a folder that was made a minute before with a file dated 30 days back, a new file, the old clone, and a folder with a clone one level down that had an uncommitted line, for which it wrote a waiting line.
- Last run, with the final wording of "Worker report" and of the removal checks, with a second throwaway bot: a worker cloned the remote, made one commit and one new file that it must not commit, and ran the tool with the made-up password and token. Its folder in `results/` held `RESULT.md`, a bundle with the commit, a copy of the new file and the tool output with both values taken out. A new clone got the commit from the bundle. The clone was gone, and a search of the bot's folder found neither value. A removal worker brought the one commit of a hand-made project back in a new clone, found the notes file the same as its copy, and removed the project and its folder.
- Quiet heartbeat: the run started no worker thread, and the project had the same threads before and after. It was one new session, with one new session file of about 0.5 MB. With `freshSession: false`, two more runs wrote no new session file and added about 80 KB each to an older one. They went on in the first session of the check-in thread, not in the newest one.

That a bot speaks at any hour again (version 16) was tested on 2026-12-03, with Claude Code 2.1.334 on T3 Code 0.1.13, with one throwaway bot in a throwaway bots root. The bot folder held a copy of the skill, and the installed plugin was switched off for that folder. A test thread started the scheduled tasks by hand. No person typed a message. The bot file of the test bot said that a message from the test thread counts as typed by the owner. Every test ran between 23:49 and 23:53 in the time zone of the test bot's Check-ins table. The test bot and its worker ran on Claude Sonnet 5.5. Each test ran once. Only the wording of the "Version 16" line changed during the tests, and the update test ran with the final files.

- Quiet: a heartbeat found one notice and no decision. The check-in thread logged the notice and replied `quiet`. The bot's own thread had the same items and the same update time before and after.
- Decision: the next heartbeat found the notice and one new decision. The check-in thread wrote one waiting line with a pick and a date for the decision and none for the notice, and sent one `CHECK-IN` message. The bot's own thread told the owner the decision and the pick.
- Morning list: the daily check-in sent one `CHECK-IN` message with the list: the waiting line with its pick and date, nothing broken and nothing closed. The bot's own thread told the owner. The root had no chief.
- Worker result: on a question from the test thread, the bot started one worker and ended its turn. The worker's result woke the bot's thread in a turn with no message, and the bot gave the answer there.
- Update: the test thread set the bot file back to `Rules seen: 15` and added a `Speaks:` line. It added two waiting lines: one asked to move the daily check-in because it lay at night, and one asked to move it for another reason. On a reset message in a fresh session, the bot took out the `Speaks:` line and the first of the two lines. It kept the second line and the decision, set `Rules seen: 16`, logged the change and committed.

A task as its own project, and a removal that is refused (version 17), were tested on 2026-12-03, with Claude Code 2.1.334 on T3 Code 0.1.13, with one throwaway bot in a throwaway bots root and one throwaway project. The bot folder held a copy of the skill, and the installed plugin was switched off for that folder. No person typed a message. The bot file of the test bot said that a message from the test thread counts as typed by the owner. A test hook in the settings file of the bot folder refused `t3_project_delete` in every thread. The test bot, the lead and the worker ran on Claude Sonnet 5.5. Each test ran once. After the tests, only the words "every page" were added to the rule.

- Quick lookup: the test thread asked for three counts of one file. The bot did the lookup itself, and it started no project and no worker.
- Project: on "build me a small Python script", the bot started one T3 Code project with one lead thread and no worker thread, wrote the project under "In flight" and ended its turn. `t3_thread_list` showed the lead as a thread with no parent, with no need for `includeSubagents`. The lead built the script and its test. It saved a bundle, `RESULT.md`, two evidence files and `SAVED.md` into the bot's `results/`, and sent one `WORKER RESULT:` message. The bot took the result, settled the lead thread, and wrote one waiting line: remove, archive or keep, with its pick.
- The owner in the lead thread: the test thread wrote one more wish into the lead thread. The lead changed the script, saved again and reported again. The bot took the second result, left the lead thread unsettled, and did not ask a second time.
- Refused removal: on "remove the project", the bot handed one worker the brief. The worker passed the four checks, and the hook refused its call to `t3_project_delete`. It tried no other way, and line 1 of its result was the command. The bot gave the test thread the command `t3 project remove --force <project id> && rm -rf -- '<folder>'` and the steps in the app, said when the checks had passed, and wrote one waiting line.
- "Done" too early: the test thread said "Done" and had run nothing. The bot found the project in `t3_project_list` and the folder on disk, said that both were still there, and kept the line.
- Done: the test thread ran the command as the bot gave it, which removed the project with its thread and then the folder. On the next "done", the bot read `t3_project_list`, found no folder, closed the line, and logged `CLOSED` with what it read.

A bot whose own thread runs on Pi was tested on 2026-12-04, with Pi 1.8.0, Claude Code 2.1.334 and Codex CLI 0.171.0 on T3 Code 0.1.13, with one throwaway bot in a new throwaway bots root and one throwaway project. The rules stayed at version 17. The bot's own thread ran on Pi with `amazon-bedrock/global.anthropic.claude-fable-5-2`. Its check-in thread and its worker ran on Claude Code with Claude Sonnet 5.5. Pi read the skill from a copy in `~/.pi/agent/skills/`. The bot folder held a second copy for the threads on Claude Code, and the installed plugin was switched off for that folder. A test thread on Pi started the scheduled tasks by hand. No person typed a message. The bot file of the test bot said that a message from the test thread counts as typed by the owner. Each test ran once, unless it says otherwise. The setup, the check-ins and the worker ran before four later changes of wording: the last line of the block "Agents", the read of a thread's agent with `t3_thread_read`, and the sections "Move" and "Reset and context". The tests of those two sections say which wording they ran with.

- Install, in scratch agent folders (`PI_CODING_AGENT_DIR`): `pi install git:github.com/wannaFlyKa/standing-bot` cloned the repository, which has no `package.json`, and Pi then listed the command `/skill:standing-bot` from the folder `skills/` of the clone. `pi install` with the path of a clone on disk listed it from that clone. With the clone set back by two commits, `pi update git:github.com/wannaFlyKa/standing-bot` and `pi update --extensions` each brought it to the newest commit. A copy in the agent folder's `skills/` was listed, and so was a copy in `~/.agents/skills/`, with `HOME` set to a scratch folder. With the package and a copy at once, Pi listed one skill, the copy.
- T3 Code: a thread on Pi had `T3CODE_THREAD_ID`, and the T3 Code tools under the names `mcp__t3-code__<tool>`, most of them after a `tool_search`. `delegate_task` with no `target` started a child on Pi with the same model and the same thinking level. With only `claudeAgent` as `providerInstanceId`, T3 Code chose Claude Opus 5.5. With `codex` and a model, the child ran on Codex. With the Pi model id `amazon-bedrock/anthropic.claude-fable-5-2`, without `global.`, T3 Code started the child, and its run failed with a validation error from Bedrock.
- Create: a worker on Pi followed "New bot" and "First use", with the owner's words for a second bots root in its brief. It made the root, the bot folder as its own repository, the project and the thread. The new thread got Pi and the same model with no `modelSelection`.
- Rules: the new thread on Pi had the shared rules and the bot file in its context. Before it read either file, it knew that the bot file said `Setup: pending`, and that it must add the `Thread:` line, which only the shared rules ask for. Later it read only the version line of the root's file. The bot folder is its own git repository below the root.
- Setup: the bot read the skill at `~/.pi/agent/skills/standing-bot/SKILL.md` and asked its questions in the chat, as "question 1 of 10". It read who sent each answer. For the agents it called `orchestrator_capabilities` and wrote the lines `Worker`, `Check-ins` and `Review` with the ids `claudeAgent`, `claude-sonnet-5-5`, `codex` and `openai.gpt-6.2-sol`, and no `Lead` line. On "confirm" it made the two tasks, launched the check-in thread with that `modelSelection`, added the two guard entries to a settings file that already held another key, and sent the heartbeat task to the check-in thread. That thread, on Claude Code, took the task. The bot said that the guard acts in the check-in thread only.
- Check-in, quiet: one run of the check-in thread on Claude Code. Its log entry had `CLAUDECODE=1`. It snoozed itself and replied `quiet`, and the bot's own thread had 63 items before and after. A call to `delete_scheduled_task` with a made-up id was refused there with the guard's message for the check-in thread. So the guard file that a bot on Pi wrote acts in a check-in thread on Claude Code.
- Check-in, alert: with another first line in the watched file, the check-in thread sent one `CHECK-IN` message. The bot on Pi read who sent it and told the owner.
- Worker: on a job from the test thread, the bot on Pi called `delegate_task` with the `target` `claudeAgent`, `claude-sonnet-5-5`. The worker's own output had `CLAUDECODE=1` and a thread id that starts with `thread:delegated-task:`. It wrote its result into `results/` as "Worker report" says, and its result woke the bot's thread.
- Reset, with the older prompt: the task `reset` ran in a session of its own and replied `reset`. The next message went on in the older session, and the bot still had a word that only its chat had held. This ran twice on Pi and once in a bot thread on Claude Code, with the same result. Pi wrote one new session file for each such run.
- Reset, with the newer prompt: the scheduled run called `t3_thread_send` to its own thread with `freshContext: true` and replied `reset`. The thread then ran the message in a new session and replied `reset`. After it, the bot did not have a word that only its chat had held. This ran once in a bot thread on Claude Code and once on Pi. The test thread then set the older prompt again. On "renew the reset task", the bot on Pi set the newer prompt with one `schedule_task` call, changed nothing else of the task, and read it back.
- Move, with an earlier wording: "move the bot here" in a new thread on Claude Code made that thread the bot. It set the `Thread:` line, bound the task `reset` to itself and read it back. There a call to `t3_project_read` was refused with the guard's message for the bot's thread. Then "move the bot here" in the older thread on Pi failed once: that thread answered that the bot was there already, from the bot file that its session had loaded before the move.
- Move, with the final wording: a thread on Claude Code whose session held the older bot file read the file from disk, moved the bot, and sent the thread on Pi the message with `freshContext: true`. That thread replied `moved` in a new session. Then the thread on Pi moved the bot back: it read the file from disk, set the line, bound the task `reset`, read the agent of the old thread, told the old thread, and said that the guard acts in the check-in thread only and that a thread on Pi has none. Last, the test thread set the `Thread:` line to the other thread by hand, and "move the bot here" in the thread on Pi went by the file on disk and moved the bot again. The check-in thread and the heartbeat task stayed as they were in each move.
- Provider change: the test thread changed the provider of the bot's thread with `t3_thread_configure`, from Pi to Claude Code and back. The thread kept its id. On Claude Code it found both guard entries in place and changed nothing. Back on Pi it went on in its last Pi session.
- Project with a review: on "build this, it is not urgent", the bot on Pi started one project with one lead thread, and the brief had the line `Review:` with `codex` and `openai.gpt-6.2-sol`. The lead ran on Pi, because the bot file had no `Lead` line. It built two scripts, and had one child on Codex review the commit. The review named two faults. The lead fixed both, saved a bundle, `RESULT.md` and `SAVED.md` into the bot's `results/`, and reported. The bot took the result, settled the lead thread and asked once: remove, archive or keep.

A bot on Pi whose lead follows another skill was tested on 2026-12-04, later on the same day and with the same versions, with a second throwaway bot and one throwaway project. The other skill was `orchestrate` from https://github.com/wannaFlyKa/orchestrate, installed for Pi as a package. It tells a lead how to run one task with helpers. The test thread made the bot's folder and its bot file by hand, with a `Worker` line and no `Review` line. The bot and the lead ran on Pi with `claude-fable-5-2`. Each test ran once.

- Rule: on the words "each project brief says: Use the orchestrate skill. Research and coding helpers on Claude Code with claude-sonnet-5-5, and the review on Codex with openai.gpt-6.2-sol", the bot wrote that rule under "Rules that are only for this bot" and committed.
- Project: on "build this", with no word about helpers, the bot put the rule into the brief. The lead on Pi loaded the skill `orchestrate`. It started three coding helpers through `delegate_task` with the `target` `claudeAgent`, `claude-sonnet-5-5`, each in a worktree that T3 Code made, and three review rounds with the `target` `codex`, `openai.gpt-6.2-sol`, which is the limit of that skill. It fixed the 13 findings, saved a bundle, `RESULT.md` and `SAVED.md` into the bot's `results/`, and sent one `WORKER RESULT:` message. The bot took it and settled the lead thread.
- Removal, with the older check 3, which let no worktree outside the folder pass: on "remove the project", the bot handed the removal brief to one worker, which ran on Claude Code by the `Worker` line. The worker stopped at check 3 and deleted nothing, because the three worktrees of the coding helpers lie outside the project's folder, under T3 Code's own folder. The bot asked the owner whether a worker may remove them.
- Removal, with the final check 3, with a third throwaway bot and a project whose lead had started two coding helpers in worktrees. The test thread wrote a new file into one of those worktrees: the worker stopped at check 3 for that file and deleted nothing. With the file gone, the test thread made a worktree of its own outside the folder, clean and on a branch: the worker stopped at check 3, because that worktree belongs to no thread of the project, and deleted nothing. With that worktree gone, the worker passed the four checks. It found each of the two worktrees to be the `worktreePath` of a coding thread, clean and on a branch, and it brought each commit back from the lead's bundle in a new repository. It deleted the project with its four threads and removed the folder. T3 Code had removed the two worktrees when it deleted the project, so `git worktree remove` found nothing to do. The bundle in the bot's `results/` stayed. Each time the bot asked the owner again before the next try, because an approval counts once.

Leads by the kind of task, and the bot's rules in each brief, were tested on 2026-12-04, with the same versions, with a fourth throwaway bot on Pi and two throwaway projects. The test thread made the bot's folder and its bot file by hand, with a `Worker` line, a section "Never" with three rules, and a rule that each Python file of a project starts with one given comment line. Each test ran once.

- Lines: on the words "a complicated task: a lead on Pi that uses the orchestrate skill, with helpers on Claude Code and the review on Codex; each other task: a lead on Claude Code, which does the work itself; and a Codex review of each change that is not urgent", the bot wrote two `Lead` lines in that order and one `Review` line, with the ids from `orchestrator_capabilities`, and committed.
- A plain task, one script with a test: the bot took the second `Lead` line and launched the lead on Claude Code with Claude Sonnet 5.5. The brief had the words of that line, the rules under "Must ask first", "Never" and "Rules that are only for this bot" word for word, and the line `Review:`. The lead did the work itself and had one child on Codex review it. The review named one fault, and the lead fixed it. Both files started with the comment line.
- A task of four parts that must fit together: the bot took the first `Lead` line, said so, and launched the lead on Pi. The brief had the words of that line and the same rules, and no line `Review:`. The lead followed the `orchestrate` skill: four coding helpers on Claude Code in worktrees, and one review round on Codex, as the owner's words for the task said. All 14 Python files of the result started with the comment line, and the package used only the standard library.

## What was not tested

- A message typed by a person as the owner's word for a setup change or an approval, which is the `createdBy: user` case.
- A bot that runs on Codex, or on any agent other than Claude Code and Pi.
- Any T3 Code version other than 0.1.9, apart from the version 14, version 15, version 16 and version 17 tests, which ran on T3 Code 0.1.13.
- The skill after the changes above, apart from the guard tests, the version 6 update tests, the finished project tests, the own thread tests, the version 9 tests, the version 10 tests, the version 11 tests, the version 12 tests, the version 13 tests, the version 14 tests, the version 15 tests, the version 16 tests and the version 17 tests.
- The setup interview with the guard step.
- The guard in a thread that a person made in the app. Every test thread was made through a T3 Code tool.
- The guard in a Claude Code session outside T3 Code that has no `T3CODE_THREAD_ID`.
- The guard against a tool of an MCP server that a plugin brings.
- "update the rules" typed by a person in a bot thread.
- A bot that sees a newer rules version after an update of the plugin. The update commands were run with no bot, from version 7 to version 8.
- The owner's typed answer `remove`, `archive` or `keep`, and a bot that hands the removal or the archive to a worker. A test thread gave each worker its brief.
- A removal that stops because a thread runs, a file is uncommitted, a stash exists, or a file outside a repository may be the only copy of work. Only the stop for a commit that is not on the remote was run.
- Under version 9: a commit after a setup change or a move, a commit on the owner's word, a commit by a bot with no daily check-in, and a reset at 04:00 for a bot with no daily check-in.
- Under version 10: the unread mark and a desktop notification for a quiet check-in, which no T3 Code tool shows to an agent. "Move", and "Change" with a new check-in. A bot from older rules that has the task `reset` already. The reset choice "never". An ESCALATE after a message from the check-in thread. A bots root with real bots.
- Under version 11: a message typed by a person in a worker's thread, and the typed words "remove the bot". What the sidebar shows for a pinned lead thread. A removal that stops at a check. A removal that starts in a thread that is not the chief's. The chief's "what needs me?" through a worker. A bot that moves from version 10 to version 11.
- Under version 12: a bot with `Rules seen` below 11, which reads the older entries in the skill. A new chief that "Setup" makes with the block from the skill. A bot message of another kind than ESCALATE, which a bot rejects. The words in the guard's matcher against the tools of a real mail, chat or ticket server: the test used one test tool.
- Under version 13: the owner's typed answer to a line of the list, and the owner's "that is not done" after a close. A daily check-in that its schedule starts at its own time: a test thread started each one. A list with more than 10 waiting lines. A bot with no daily check-in. A source that is a ticket system, a repository host or a change request: the test sources were local files and a local git repository. The unread mark and a desktop notification, which no T3 Code tool shows to an agent.
- Under version 14: the same checks on T3 Code 0.1.9. There, the fields `hasMore` and `nextPosition`, and an update that leaves `freshSession` as it was, were read in the code and not run. A message typed by a person. A message from an agent on a linked machine. The rest of the skill on T3 Code 0.1.13: setup, the guard, the chief, the morning list, a project, a removal and the update of the rules.
- Under version 15: a worker thread or a scratch file that is 7 days old. The test used 10 minutes. A bot with hundreds of old worker threads. A message from a linked environment: the test machine had none, and the first line that T3 Code 0.1.13 puts before such a message was read in the code. A lead that follows the final wording of its save steps: the lead in the test had an earlier one, and the test thread made the later saves by hand. The count task of "Version 15" in its final, shorter form. The last two changes to the cleanup step, which came after its last run: the change time of the entry itself, and a worker that waits. Evidence that cannot be got again. A project with more than one repository. A save of more than 20 MB, and evidence of more than 1 MB that cannot be got again. The cleanup question in the setup interview. A bot with no daily check-in. A worker or a lead on Codex. The same on T3 Code 0.1.9.
- Under version 16: a message typed by a person. A weekly or a monthly check-in at night, and a break at night. A bots root with a chief. A bot with `Rules seen` below 15 that takes the version 16 rules. A check-in that its schedule starts at its own time: the test thread started each one. A model other than Claude Sonnet 5.5 for the test bot. The same on T3 Code 0.1.9.
- Under version 17: a message typed by a person, in the bot's thread or in the lead thread. A refusal by a permission prompt of T3 Code or of the agent: the test used a hook. A removal where only the folder is left. The steps in the T3 Code app, which were read in the app's code and not clicked. A daily check-in while the line for a refused removal is open. A lead that still runs when the bot takes its result. A task with no code change that runs as a project. Three projects in flight at once. A bot with `Rules seen` below 16 that takes the version 17 rules. A lead or a worker on Codex. A model other than Claude Sonnet 5.5. The same on T3 Code 0.1.9.
- Under the Pi tests: a message typed by a person. A bot whose check-in thread runs on Pi, and a worker or a check-in on Pi that needs an MCP server. The line `Lead`, and a lead on Claude Code that asks Codex for a review. A task that is urgent, for which the bot leaves the review out. A change of the line `Check-ins` for a check-in thread that exists. A check-in or a reset that its schedule starts at its own time: the test thread started each one. A daily check-in, the morning list, the cleanup, a chief, an update of the rules, a removal, pause and resume, all with the bot's thread on Pi. The existing guard tests with a bot on Pi beside them: only two refusals were run, one in each kind of thread on Claude Code. A Pi package that brings a question tool. A folder that is trusted in Pi, and a `.pi/` folder in a bot folder. Other MCP servers in `~/.pi/agent/mcp.json`: that a thread on Pi gets them, and none of Claude Code, was read in Pi's documentation and in T3 Code's code. Whether Pi removes old session files: its documentation names no setting for it. The two copies of the skill at two rules versions. A bot on Codex with a section "Agents". The package install with the final files: it ran with the published repository, which has the same layout and not yet these changes, and the test bot read the final files from a copy in `~/.pi/agent/skills/`. The newer reset prompt and the message to the old thread on T3 Code 0.1.9, which may not know `freshContext`. A bot on Pi after a restart of T3 Code. Leads by the kind of task: a task of which the bot cannot tell the kind, a lead on Codex, a rule of the bot that goes against a skill, and the bot's rules in the brief of a bot on Claude Code or Codex. With the `orchestrate` skill: a task that the lead does with no helper, a worktree that is still there after T3 Code deletes the project, which the worker then removes with `git worktree remove`, a helper worktree with a detached `HEAD`, and a removal that is refused while such worktrees exist. A model other than `claude-fable-5-2` on Pi, Claude Sonnet 5.5 on Claude Code and `gpt-6.2-sol` on Codex.

## Rules version

The rules carry a version in two places that must match: the line `Rules version: 17` in `shared-rules.md`, and the words "Rules version 17." at the end of the skill description in `SKILL.md`. Bots compare the two to find updates. The description is YAML, so it must not hold a colon followed by a space.

## License

MIT. See [LICENSE](LICENSE).
