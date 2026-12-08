# Changelog

All notable changes to Longhaul are recorded here. The format follows Keep a Changelog; the version is the plugin's, from `.claude-plugin/plugin.json`. Each release bumps the version in both `plugin.json` and `marketplace.json` (a test keeps them equal): users on a cached copy get an update only when the string changes.

## 0.3.25 - 2026-12-08

A folder kept for some accounts, while they stay usable everywhere else.

### Added

- **`longhaul folders NAME --keep PATH`: keep a folder for some accounts while they stay usable everywhere else.** Before, the only way to reserve a folder was an account's own list of folders (`--add`), which also limits that account to those folders, so a folder could not be given to two accounts that should still cover for a third everywhere else. Now `longhaul folders A --keep ~/client-app` and `longhaul folders B --keep ~/client-app` make a chat in `~/client-app`, or in a folder inside it, run only on A or B. When both are at their limits it waits for the first reset; no other account is used there. A and B can still be used everywhere else, for example when another account reaches its limit. `--no-keep PATH` takes one off. The home folder or above it is refused, since it would keep every folder; so is a folder the account may not be used in. Every check that reserves a folder reads kept folders too: choosing an account at launch and at a limit, the refusal of a prompt sent on another account, `longhaul use`, `longhaul allow`, the doctor and the dry run. `--dry-run` says which chats running now, or started in the last 7 days, would stop at their next message. `longhaul folders NAME` and `longhaul status` say what each account keeps ("keeps ~/client-app: a chat there runs only on A or B"), and the doctor names an entry that keeps nothing. A chat's Claude can run it through `/longhaul:manage`, after your yes. In ask mode, when every keeping account is at its limit, the question at the limit can still offer an account allowed anywhere, as for a folder an account's list keeps; a chat you allow with `longhaul allow` goes through too. `/accounts` does not show kept folders yet.

### Changed

- **`longhaul help folders` and `/longhaul:manage` say how to keep a folder.** The account-check hook's help names kept folders beside the accounts' own lists.

### Fixed

- **Adding an account again whose sign-in did not finish signs it in, instead of refusing.** When `/accounts` → **Add account** (or `longhaul add NAME EMAIL`) saved the account but its browser sign-in did not finish, pressing **Add account** again said only "there is already an account called NAME". Now the same name and email go straight to its sign-in, and nothing is added twice. Asked with another folder, other folders or `--fallback`, it is still refused, and the refusal says that `longhaul setup NAME` signs it in and `longhaul folders NAME` changes where it may be used.
- **The test suite no longer reads your `~/.claude.json` or logs into your `~/.longhaul`.** Since 0.3.23 a launch shares MCP servers with the default sign-in's `.claude.json`, and the terminal tests read the real one at each launch (they never wrote it); with a large file their timed waits ran out. Some tests also wrote their log lines into the real `~/.longhaul/longhaul.log`. The suite now points both at folders of its own. Only running the tests changes; Longhaul itself does not.

## 0.3.24 - 2026-11-24

### Added

- **`longhaul connections`: which claude.ai connector or server sign-in each account lacks.** Since 0.3.23 the MCP servers' settings are shared between your accounts, but two things cannot be: claude.ai connectors, which are kept per claude.ai account, and sign-ins to servers (OAuth via `/mcp`), which Claude Code keeps per account. `longhaul connections` shows where each one is, so you can add or sign in to each once per account; it copies nothing and changes no setting. It runs `claude mcp list` on the default sign-in and on each account (each folder once), all at once and from an empty folder, so no project's servers are read. That command connects to each server to check it, so it takes a while: up to 90 seconds an account, and an account that takes longer, or fails, is named and left out. The report fits 80 columns: the connections missing on some account first, then those that need a sign-in or fail on one, then the rest on one line ("fine on every account: Claude Docs, Linear"); which accounts sign in as one email, and so hold the same connectors; and where to add a connector (claude.ai → Settings → Connectors) or sign in (`/mcp` in a chat on that account). A connector numbered on two accounts, "شات (2)" on one and "شات (3)" on the other, is taken as one kind and shown as "شات (2) / شات (3)"; two by one name on one account stay two. Only names and states are shown or kept, never a server's command or address, which may hold a path, a host or a token. `--json` gives the same as one JSON object, and `LONGHAUL_PLAIN=1` says "OK on" for ✔. The result is kept in `~/.longhaul/connections.json`, readable only by you, and `longhaul doctor` says under Accounts when you last checked and how many connections are not on every account ("Connections: last checked 14:05; 3 connections are not on every account"), from that file, without running `claude`. It runs in a terminal: a chat's Claude cannot run it.

### Changed

- **`longhaul -h` names `longhaul connections` in place of `longhaul allow ID`**, to stay on one screen. The refusal that calls for `allow` names it in full, and `longhaul help allow` has it.

### Fixed

- **A chat on an account whose sign-in is refused moves off it, and no choice of an account sends one there again.** When a turn ends because the account's sign-in was refused (`authentication_failed` or `oauth_org_not_allowed`), Longhaul now acts on it between turns, as at a usage limit: in auto the chat moves to another account and carries on the message that failed; in ask a question offers the move, in the terminal and in the VS Code panel's pane; in never, or with no account to move to, it stays and says so once, with `longhaul login NAME` to sign the account in again. Until a reply comes on that account or it is signed in again, every choice of an account passes it over while another can be used, even one at its limit, since a wait beats a chat whose every message fails. Only a reply counts as one, not the status line's next reading, which may come after a refused turn too. `longhaul status`, `status --json` (`sign_in_refused`), the doctor, the status line and `/accounts` say it. In 0.3.23 the failure was only marked: on 2026-11-24 a move at one account's limit sent three chats to another whose API refused every turn, and nothing moved them off it.
- **While a cap's question is open, the status line says the cap, not a limit**: "personal at cap 25% · move to work? /accounts", in the terminal and in the VS Code panel's status entry. In 0.3.23 it read "personal at limit · …" though the account still had room.

## 0.3.23 - 2026-11-24

A cap per account, and MCP servers shared both ways between your accounts.

### Added

- **A cap per account: use only part of it.** `longhaul cap work 25` lets your chats use at most 25% of `work`, of both its 5-hour window and its weekly one. Once either window reaches the cap, `work` is treated exactly as if it were at its limit until that window resets: no new chat starts on it, `longhaul use` refuses it, and a chat on it leaves it between turns, once Claude is idle and no background agent works, by the switching mode. In `auto` the chat moves to an account with room, with no carry-on message, since nothing was cut off; in `ask` it asks first, in the terminal or in `/accounts` ("work is at its cap (25%) until Fri 02:00. Move this chat to personal now?", with **Move now** and **Wait for the reset (Fri 02:00)** in `/accounts`); in `never` it waits for the reset. When every account is at its cap or its limit, the chat waits for the first one free, as at a limit. In the VS Code panel, the message you send next is held, not sent to Claude on the capped account, until the reset, or until you move the chat or change the cap; one notification says when it goes and how to send it sooner. `longhaul cap work 50` raises it and `longhaul cap work off` removes it, and either frees the account at once, with no `longhaul clear`; `longhaul cap` lists each account's cap and where it stands now ("work: cap 25% (now 18% of its week)"). `longhaul status`, `status --json` (`cap` and `capped_until` for each account), the doctor and `/accounts` show it: the account's page says "Cap: 25% (now 18% of its week)", "Cap: 25%, at it until Fri 02:00 (in 2 d 4 h), now 30% of its 5 hours" while it is at it, or "Cap: none", with a button for each of 25, 50 and 75% and none that is not its cap now, its row "capped until Fri 02:00" while it is at it, and **Use for this chat** is not offered then. A chat's own Claude cannot set it: like the fallback mark, it changes in a terminal or with the buttons.

  The limits: the cap is checked from the status line's reading, written after each request, so a long turn can pass it by a little; a capped account waits for its window's reset, which for the weekly window can be days; and the default sign-in with no list of accounts has no cap.

### Changed

- **An MCP server added, changed or removed on any account reaches all of them before the next chat starts**, the default sign-in (`~/.claude.json`) among them: user-scope servers, and a folder's own (local scope). Before, servers went one way, from the default sign-in to the account a chat started on: one added in a chat on a second account stayed there, and one removed came back at the next chat. Only the servers' settings (`mcpServers`) are shared, never the sign-in or any other key of `.claude.json`. Sign-ins to remote servers (OAuth via `/mcp`) and claude.ai connectors stay per account, as Claude Code keeps them. When two accounts changed one server differently, the one whose file was saved last wins, and Longhaul's log says so; a server changed on one account and removed on another is kept as changed. To tell a removal from an addition, Longhaul keeps the servers as last shared in `~/.longhaul/mcp-shared.json`, readable only by you: each server's name and a hash of its settings, never the settings, which may hold a token. The first chat after the update joins every account's servers and removes none; where two copies differ, the default sign-in's wins. A file that is missing (an account not signed in yet) or cannot be read is left alone. The terminal says what was shared or removed and from which account, by name only, and `longhaul doctor` says under Accounts when the servers were last shared.

## 0.3.22 - 2026-11-23

`longhaul inspect` starts with three lines in short, and small fixes to 0.3.21's one name for the default sign-in.

### Added

- **`longhaul inspect` and `/longhaul:inspect` start with "In short"**, right under the Conversation line: three lines of 100 columns at most, in tokens. The first says what the conversation was: its requests, the main context's peak and its compactions. The second says where most of its tokens went: the largest kind's share and the tool with the most output. The third, "Worth a look", names the one finding with the most tokens and the section that holds it: a file read again, a read after a compaction, big search results, what the guard caught, the cache written again, or subagents that used more tokens than the main conversation. With none it says nothing stands out. Each part names its source as the headings do (counted, measured, estimated or inferred), and ≈ marks tokens estimated as characters / 4. It uses the report's own numbers, says no saving, and every section below it is as before. It draws no mark, so `LONGHAUL_PLAIN=1` shows it the same. For example:

  ```
  In short [transcript, from the sections below; ≈ marks tokens estimated as characters / 4]
    30 requests [counted]; context peak 129,002 tokens, compacted once: 412,000 -> 21,000 [measured]
    Cache reads: 97% of the tokens [measured]; the most tool output: Read, ≈41,375 tokens [estimated]
    Worth a look, Read again: /code/app/f1.py, 2 more times, ≈16,250 tokens [inferred]
  ```
- **`longhaul inspect --json` ends with the block's picks**, one number each like every record: `summary_largest_kind_share` (its `item` the kind), `summary_top_tool_tokens` (the tool) and `summary_finding_tokens` (the section's name). The block's other numbers are records already.

### Changed

- **`/longhaul:inspect` has Claude lead with the In short lines in its own words**, each number as the report gives it and with its source, then offer the section "Worth a look" names, or any other. It no longer echoes the whole report: a section, or all of it, comes when you ask, unchanged.

### Fixed

- **With one account in `auto`, the message sent into the chat after its reset named it "main"** and said "every account was at its limit" of one account. It now reads "The default sign-in account hit its session limit, so longhaul waited for it to reset and reopened this conversation on it.", as it does in `ask` and `never`. The VS Code panel's notification in `auto` says "default sign-in is at its limit; the panel chat carries on with it at 14:00." in place of "Every account is at its limit…". With two accounts or more, nothing changes.
- **`longhaul add`, the guided `add` and `/accounts`' **+ Add account** refuse the name `main`**, which Longhaul's files keep the default sign-in (~/.claude) under since 0.3.21: a new account by that name would share its readings and its limit. A list that already holds a `main` keeps working as before.

## 0.3.21 - 2026-11-23

One name for the default sign-in.

### Changed

- **With one subscription, Claude Code's own sign-in is the default sign-in everywhere.** With no `~/.longhaul/accounts.json`, `longhaul status` and `/accounts` called it "Max", whatever your plan, the status line "default sign-in", and Longhaul's files "main". Now `/accounts` shows "default sign-in" on its line and "default sign-in (~/.claude)" on its page, and so do `longhaul status`, the doctor ("one subscription: the default sign-in (~/.claude)", and each chat running on it), `longhaul activity`, `longhaul usage`, the notifications and the terminal's lines at a limit, and the carry-on message after it. An account on your list named Max or main keeps its name.
- **Its page in `/accounts` offers what works for it:** its limit can be forgotten, and it says how to add a second account. Sign in, Remove, its folders and the fallback mark are only for accounts on the list, and pressing them only failed. A failed sign-in says to use `/login` in Claude Code.
- **`longhaul status --json`** gives each account a `"label"`, at the end of its row: what a person reads for it, "default sign-in" for the one sign-in with no list, else its name. `"name"` stays the name commands take: `main` for the default sign-in, the key the status line always kept its readings under. An older `/accounts` shows the name, as before.

### Fixed

- **`longhaul status` and `/accounts` show the default sign-in's use.** They read it under "Max" while the status line kept it under "main", so with one subscription the 5-hour and week use were never shown, and a limit the terminal recorded never reached the status line. Both are under "main" now. A limit recorded under "Max" by 0.3.20 is still read, and `longhaul clear Max` still forgets it; a resumed chat noted as "Max" no longer shows as "moved from Max".

## 0.3.20 - 2026-11-23

What happens at a usage limit, said in plain words where you choose it.

### Added

- **`longhaul status --json` says what this chat does at a limit** (`"at_limit"`), in a sentence or two built from the files: the account it would move to, by the same rules a move uses (the folder's rules, its first choice, a fallback last), or that it waits, for whose reset and when, if a limit is recorded. For example: "At a limit, this chat asks you before moving to work. With no answer, it waits for personal's reset." In a VS Code panel chat it follows the panel's own mode (a `"switch"` in `~/.longhaul/vscode.json` first), and is `null` where Longhaul does not run that chat: the panel not on your Longhaul accounts, or Longhaul paused there. It is `null` too with only one sign-in, outside a chat, or when it cannot be told. `"switch_source"` says where the mode in force comes from (`LONGHAUL_SWITCH`, `config.json` or `default`), and `"panel_switch_source"` the VS Code panel's (`vscode.json` too). `--no-check` gives the same.
- **`longhaul switch`**, with no mode, prints the same sentence under its line.

### Changed

- **`/accounts` Settings names the modes by what they do:** **Ask me first**, **Move automatically** and **Stay and wait**, in place of `ask`, `auto` and `never` (which `longhaul switch` still takes). The list's line reads "Settings (at a limit: Ask me first · …)". Under the choice, in place of three short dim lines, Settings says what this chat would do at a limit now ("Now: at a limit, this chat moves to work by itself, and early when personal is nearly full and the chat is idle.") and where the choice comes from: set there and saved in `~/.longhaul/config.json`, the default, or `LONGHAUL_SWITCH` in the environment, which wins over it. The VS Code panel's own mode, where it differs, is named with where it is set. Each line fits the pane's width, 80 columns at most. An older `longhaul.py` gets one line on each mode, as before.

## 0.3.19 - 2026-11-19

Easier to read at 80 columns, in a low-contrast theme and with a screen reader; an icon, and CI green again.

### Added

- **`LONGHAUL_PLAIN=1`** draws words where Longhaul draws marks, for a screen reader, which reads ✔ as "check mark" and · as "middle dot". `/accounts` puts OK, Failed or Warning first in place of ✔ ✘ ⚠, puts `, ` between a row's parts, names the keys in words and leaves out the `›` on the focused line (the focus ring still shows it). `longhaul doctor` prints OK:, Failed: and Warning: in place of its marks. The status line and the VS Code panel's status entry use `, ` and "moves to" in place of `·` and `→`. `longhaul help plain` says the same.
- **An icon**, `.claude-plugin/icon.png` (1024 px, drawn from `.github/assets/longhaul-icon.svg`): the context rising, a compaction, the checkpoint coming back, on the road. Claude Code's plugin check now asks for one.

### Changed

- **`/accounts` rows fit 80 columns.** A row with every part filled ran to about 110 columns and wrapped in the middle of a phrase. Now where the account may run, its fallback mark and "this chat" are on a line of their own under its row; a long row breaks between its parts, never inside one, and follows the pane's width. Folders too long to name there are counted ("only in 3 folders"); the account's page still names each one. On an account's page, the fix for Use for this chat sits under its reason.
- **Facts in `/accounts` are no longer dim.** Where an account may run, its email, its sign-in folder and the "Here, in ~/x: … may be used." line were drawn dim, which is hard to read in many themes. They are in normal weight now. Dim is kept for hints: the keys, a sign-in still "checking…", progress lines and notes beside a button.
- **Masked emails read `y…@example.com`**, in `longhaul status --json` and `/accounts`, in place of `y•••@example.com`, which a screen reader read as "y bullet bullet bullet". As before, only the first character and the domain are shown.
- **`longhaul doctor` on a terminal that cannot show ✔** now prints the same words as with `LONGHAUL_PLAIN=1` (OK:, Failed:, Warning:), in place of `ok`, `XX` and `!!`.
- **The README banner** says what Longhaul does now: it saves a checkpoint, then compacts at 400k tokens; moves a chat to another of your accounts at a limit; and shows where the tokens went.

## 0.3.18 - 2026-11-18

Help that fits one screen, `/accounts` that shows its accounts at once, and two shorter words.

### Added

- **`longhaul help [COMMAND|hooks|all]`.** `help COMMAND` prints that command's entries from the full list of commands, `help start` the options of a plain `longhaul`, `help hooks` the commands the plugin's hooks run (you need not run them), and `help all` the whole list, as `-h` printed it before.
- **`longhaul login NAME`**: the same as `longhaul setup NAME --relogin`.
- **`wait`**, another word for the switching mode `never`, wherever a mode is given: `longhaul switch wait`, `--switch wait`, `LONGHAUL_SWITCH=wait` and `longhaul pipe --switch wait`. It is saved as `never`, the word older copies of Longhaul and `/accounts` read.
- **`longhaul status --json --no-check`** gives the same object at once, with no sign-in checked: each account's `signed_in` and `as_expected` are null, and `"checked"` is false (true in the full form). It starts no `claude`, so it never waits on an account that does not answer. Plain `status` is unchanged.

### Changed

- **`longhaul -h` fits one screen**: 49 lines, none wider than 80 columns. It says what Longhaul does, then lists the commands a person types, one line each, grouped: start Claude here, accounts, at a limit, see what happened, fix, set up. Before, it printed all 362 lines of the full list, which opened with an old description and named the commands only the plugin's hooks run.
- **From a chat**, `longhaul help` in each of its forms, `longhaul login NAME` and `longhaul switch wait` run, as `-h`, `setup NAME --relogin` and `switch never` do.
- **`/accounts` shows its accounts at once.** It used to say "Reading Longhaul's accounts…" until every sign-in was checked: a few seconds, and 20 seconds when one account did not answer. Now the list comes first, each sign-in "checking…", and the sign-ins fill in when the checks are done. If the checks fail, the list stays and says why, each sign-in "could not check". After a change, its result shows once the list is read again, without waiting for the checks, and the list never goes blank while it is read.

## 0.3.17 - 2026-11-17

See what a change would do before it is made; and two more commands a chat may run.

### Added

- **`longhaul folders NAME ... --dry-run [--json]`** says what a folder change would do and changes nothing: where the account may then be used, which folders would be kept for it, and which chats running now, or started in the last 7 days, would have their next message stopped. It uses the same rules as the change itself.
- **`longhaul remove NAME --delete-folder --dry-run [--json]`** says what the delete would take (the sign-in folder, its size, and whether the chat history only links into `~/.claude` and so stays), and deletes nothing.
- **`/accounts` previews each change.** A folder added or taken off, or every folder limit removed, shows what it would do and which chats it would stop, then waits for **Apply**. **Remove and delete its sign-in folder…** shows what goes, and says your project folders are never touched.

### Changed

- **From a chat**, `longhaul activity` and `longhaul panel status|pause|resume` run (the owner's yes): `/longhaul:manage` can say what Longhaul did today and pause or resume it in the VS Code panel's chats on your word. Before, both were refused with the wrong reason. A repair that fixes, and the dry runs, still run only in a terminal or `/accounts`.

## 0.3.16 - 2026-11-17

What Longhaul did by itself, and why, in one place; and one status line, the same in the terminal and in the VS Code panel.

### Added

- **`longhaul activity [--chat ID] [--days N] [--json]`** lists what Longhaul did by itself, and why, from its own log: the account a chat started on or moved to, a message it stopped, a limit it recorded or forgot, a carry-on, a question, a checkpoint saved or put back, a compaction, a repair, a pause. Today by default, this chat first. Times, ids, account names and folders only, as the log holds; a line it cannot read is left out.
- **An Activity page in `/accounts`**, drawn from the same list, with **Earlier days**; the list's first lines say which account this chat is on, and why.
- **A start line in the log**: which account a chat starts on, moves to or reopens on, and why ("prefers work, and it had room").
- **`status --json`** gives `"chat"` (the chat it runs in, its account and why) and `"line"` (its status line).

### Changed

- **One status line.** The terminal's status line and the panel's status entry use the same words: the account first, at most one event (at limit and a question, carries on at a time, stopped, moved from another account, a choice pending, a message stopped), then the 5-hour and week use (a reset time only at 70% or more), the context size, and `update` last. For example `work · 5h 91% (14:00) · wk 40% · ctx 88k`, or `personal at limit · carries on 14:01 on work`.
- **The default sign-in** (`~/.claude`, which no account of yours names) is called "default sign-in" on the status line, in place of "main".

## 0.3.15 - 2026-11-17

Longer before a compaction, and a way out of a stuck state from the accounts screen.

### Changed

- **Claude Code chats are asked for a checkpoint, and compacted, at 400,000 tokens of context, not 200,000.** Compacting at a fifth of a 1M window went worse in the author's long work (5.2 corrections per 100 messages at 200,000, 2.1 at 400,000; not a significant difference), and a test of 8 real compactions near 400,000 found recall no lower than at 200,000 (72% against 78% with the checkpoint; not significant either). On a model with a 200k window Claude Code compacts by itself first, so nothing changes there. Codex chats stay at 200,000, since Codex compacts by itself before 400,000. `LONGHAUL_CHECKPOINT_AT` still sets it; the first-chat line and the doctor name the threshold in force.
- **The plugin's description** in `/plugin` says what Longhaul does, and that every measurement is published, the misses included.

### Added

- **`longhaul panel pause`, `resume` and `status`** turn Longhaul's part in VS Code panel chats off and on, without editing `vscode.json` by hand (its other keys are kept). A change counts for the chats opened after it.
- **`longhaul repair --fix ID`** makes one finding's fix alone, after a yes or with `--yes`; the ids are in `repair --json`.
- **A Troubleshoot page in `/accounts`**: what `repair` finds, each with a **Fix** button that asks first, and **Pause** or **Resume Longhaul in panel chats**. From a chat, `/longhaul:manage` still only lists.

## 0.3.14 - 2026-11-15

One fix from a measurement. In the task-success test of 2026-11-14 (the wiki's Measurements page), every checkpoint made its next action a wait for the user, who had paused the work, and one run in 24 stopped on it after the user had said to carry on. No run without the checkpoint stopped.

### Changed

- **The checkpoint skill keeps `next_action` the work itself, never a wait**, in Claude Code and in Codex: when the user paused, that goes in `owner_said`; an open question goes in `blocked` with the answer Claude would take.
- **A checkpoint put back says the user's newest message comes first**, in one line before the files changed since, within the 9,000 characters: when the message says to carry on, Claude starts on the next action, and goes ahead on an open question that has a proposed answer, saying so.

The wording is checked by tests; its effect on the work has not been measured again.

## 0.3.13 - 2026-11-13

A middle step between a stuck state and an uninstall: until now the only sure way out of a stuck state was `longhaul uninstall --purge`, which deletes everything Longhaul kept.

### Added

- **`longhaul repair [--dry-run] [--yes] [--json]`** finds what is stuck or broken in Longhaul's own records and says each in one line, with what its fix does: a carry-on or a question whose relay is gone (the chat closed without taking it away), an answer with no question, a `use` choice no chat will take (over 30 days old, or naming an account no longer on the list), a recorded limit that is not a time (one whose time has passed is left alone: every part of Longhaul already reads it as no limit), a broken `accounts.json` (with the JSON error's line and column), and VS Code's wrapper pointing at a Longhaul that is gone. In a terminal each fix asks first; `--yes` makes them all; `--dry-run`, and a run with no terminal and no `--yes`, only list. `--json` gives the list as `[{"id", "what", "fix", "fixable"}]` and changes nothing. Each fix made writes one line to the log. A healthy home says "Nothing to repair."
- **Each write of the accounts list keeps a last good copy**, `accounts.json.last-good` in Longhaul's home. When a hand edit breaks `accounts.json`, `longhaul repair` puts the copy back after a yes and keeps the broken file as `accounts.json.broken`.
- **A carry-on's record names its relay's process**, as a question's does, so repair can tell one that still waits from one no relay is left to send.

### Changed

- **`longhaul doctor` names `longhaul repair` where it would fix something**: a new Stuck records line, under To fix, only when a wait, question, `use` choice or recorded limit is stuck; the accounts line when a last good copy can be put back; the VS Code panel's line when its wrapper is gone.
- **From a chat**, the plugin's command runs `repair --dry-run` and `repair --json`, and refuses a repair that fixes: `/longhaul:manage` shows the list and tells you to run `longhaul repair` in a terminal.

## 0.3.12 - 2026-11-13

A first run shows what already works, not a score that reads as failure (the UX review of 2026-11-11, first run, items 1 and 2).

### Changed

- **The first chat's pop-up says what works now.** "7 of 9 quick checks pass" read as two failures when the misses were extras such as the status line. It now names only what the quick checks found working, and one thing to try: "Longhaul <version> is on. Working now: checkpoints, auto-compact at 200k tokens and the read guard. Try it: /longhaul:checkpoint, then /clear. Extras: /longhaul:doctor." When a line is a real problem, the end says "1 to fix: /longhaul:doctor." instead. The VS Code panel's pop-up says the same.
- **`longhaul doctor` leads with what is to fix and groups its checks.** The first line is "Longhaul <version> · nothing to fix" or "· 2 to fix"; then To fix, Working now, Worth adding, and Not for you right now (one subscription, no VS Code, no Codex, the code index turned off). The checks and what they say are the same. The extras (the terminal command, updates, the status line, the VS Code panel, the code maps, the hooks' load, Codex) are worth adding when they are not set up, and to fix only when they are set up and broken. The step that comes first ends the list, in place of "N of M set up. Next: …".
- **The doctor prints the terminal command's setup line on a line of its own**, so it can be copied whole.
- **An extra not set up is drawn ⚠ under Worth adding, never ✘**, and code maps that are not built go under Not for you right now: a map saved no tokens in the benchmark, so the doctor does not urge one.
- **The README starts with "Try it in a minute"**: a checkpoint, `/clear`, "where were we?", then `/longhaul:inspect`. Its folders paragraph names the button **Remove all folder limits…** (before: Anywhere).
- **With no Codex folder, the doctor's Codex line says so**, under Not for you right now; it used to leave the line out.

## 0.3.11 - 2026-11-13

The doctor stops suggesting what a measurement found no gain from, and the accounts screen says only what is true when it cannot read the accounts.

### Removed

- **The doctor no longer suggests a "# Compact instructions" block for CLAUDE.md.** The live control of 2026-11-12 gave that sentence to a real `/compact` on 8 compactions: recall was 1.0 point lower than a plain `/compact` (−6.7 to +4.6), so nothing shows it helps. The README says so instead.

### Changed

- **`/accounts`, when it cannot read the accounts, no longer says that switching is paused.** Switching runs in the chat's relay, not in the pane, so a read that failed only in the pane leaves it running; the pane now says "Your chats still run; this screen works again once this is fixed."

## 0.3.10 - 2026-11-13

UX quick wins from the review of 2026-11-11: Longhaul's words say what it did, when a limit was seen, and which chats carry on.

### Added

- **`status --json` says when each account's usage was last read**: `reading_at`, in epoch seconds, or null when there is no reading. It stays after the windows it read have reset, so the screen can tell a limit seen a minute ago from one seen two days ago, and "room now" from "not known".
- **`longhaul clear` names the chats that carry on.** `clear` and `clear NAME` name each panel chat waiting for a limit they forgot, by its short id and its folder, or say that no chat in the panel carries on because of it. A terminal waiting for it carries on as before; it keeps no record, so it is not named.

### Changed

- **Mac notifications are titled "Longhaul"**, not "Claude", so a Longhaul action no longer reads as Claude's.
- **The guided `longhaul add` keeps the default switching mode, `ask`, on Enter.** Enter at "move the conversation to another allowed account by itself?" saved `auto`; the question now names the default, and only a y saves `auto`.
- **The terminal's limit question is shorter**: "Max hit its weekly limit (resets Fri 02:00, in 2 d). Move this chat to Pro now?  y move · n wait for Max · q quit Longhaul. No answer means wait, then carry on with Max." The terminal's other questions at a limit take the same keys line.
- **`/accounts` says why Use for this chat is not offered**, with the action that fixes it where there is one: sign in, forget the limit, or add this folder to the account's folders.
- **A limit shows how far off it ends and when it was seen**: "limit until 14:00 (in 2 h), seen 11:52". An account with a reading and no limit says "room now".
- **An account's own folder is its "sign-in folder"** everywhere in the pane; the Remove questions say that your project folders are never touched.
- **Remove all folder limits…** (before: Anywhere) asks first and names the folders it un-reserves.
- **An account's first-choice folders show on its page**, each with Remove.
- **A failed action shows its reason in plain text**, the raw output behind Details. An account page opens on a harmless control, not on Sign in again.
- **The limit question's buttons say what they do**: "Wait, carry on at 02:01" and "No, leave this chat stopped".
- **Pop-ups carry no commands**: a refused message says "Nothing was sent. Type /accounts to move it."; a newer release points to `/longhaul:doctor`.

## 0.3.9 - 2026-11-11

You choose the account a chat runs on, a recorded limit that is over is forgotten and the chats waiting for it carry on, and an account can be removed with its folder.

### Added

- **`longhaul use NAME [--chat ID]`** runs a chat on the account you name. A VS Code panel chat moves the next time Claude is idle in it; any other chat starts there when it is next opened. It refuses an account not allowed in the chat's folder, at its recorded limit or not signed in as expected. It is no lock: at a usage limit the switching mode decides, as for any chat.
- **A folder's preferred account.** `longhaul folders NAME --prefer PATH` makes NAME the first choice for a new chat in PATH or a folder inside it, and for a chat there that moves at a limit, while NAME has room; `--no-prefer PATH` takes it off. `longhaul status` and `longhaul folders NAME` show it.
- **`longhaul remove NAME --delete-folder`** takes the account off the list and deletes its folder, with the chat history kept in it, after saying what goes and a yes (`--yes` without asking). It checks first and changes nothing when the folder is `~/.claude`, is used by another account, is a link, is outside your home folder, or a chat still runs on it. Plain `longhaul remove NAME` keeps the folder, as before. Longhaul does not sign the account out: on a Mac the Keychain entry for that folder may remain.
- **`longhaul clear NAME`** forgets one account's recorded limit. `longhaul clear` says which limits it forgot and until when each had been recorded.
- **`/accounts`** has three more buttons on an account's page: **Use for this chat**, **Forget its limit** and, under Remove, **Remove and delete its folder**, which asks a second time.
- **`longhaul doctor`** names the `~/.claude-*` folders no account uses, with their sizes.
- **`/longhaul:manage`** runs `use NAME`, `clear NAME` and `folders NAME --prefer PATH`, each after your yes in the chat. Deleting an account's folder stays yours: the `/accounts` button or a terminal.

### Fixed

- **A chat waiting at a limit went on waiting after the limit was forgotten.** `longhaul clear` emptied the record, but an open panel chat kept its own schedule and a terminal kept its wait, so nothing happened until the recorded time. Both now see the record go and carry on within a few seconds: on the chat's own account in every mode; to another account as the switching mode says, so `ask` still asks first.
- **A recorded limit outlived the limit.** When an account was reset before its time, Longhaul waited until the recorded time all the same. A reply on the account after the limit now forgets the record, and so does a sign-in started in a chat on an account with no email on Longhaul's list. A limit reset early that no chat has replied on since is still not noticed by itself: `longhaul clear NAME` forgets it.

## 0.3.8 - 2026-11-06

An account can be a fallback, used only when no other account has room. `/longhaul:manage` can change where an account may be used. The output filter is off by default, and Claude Code is checked up to 2.1.318.

### Added

- **A fallback account.** `"fallback": true` on an account in `~/.longhaul/accounts.json` means it is used only when no other account allowed in that folder has room. At a limit, a chat moves to a normal account with room first, even when the fallback's allowance expires sooner. It goes to the fallback only when every normal account is at its limit or not allowed there. The early move off a nearly full account never goes to a fallback, and a chat on a fallback is not moved off it when a normal account has room again. When every account is at its limit, the first reset still wins; at the same reset, a normal account goes first.
- **`longhaul fallback NAME [on|off]`** says whether an account is a fallback, or sets it, and writes `accounts.json` the way `longhaul folders` does. `longhaul add NAME EMAIL --fallback` marks a new account at once. `longhaul status`, `status --json` (`fallback`), the doctor ("(fallback)") and `/accounts` show it: the account's line says "fallback", and its page has **Use as fallback** or **Use as a normal account**. A chat's `/longhaul:manage` can't run it: the plugin refuses it.
- **`/longhaul:manage` changes an account's folders.** The plugin's `bin/longhaul` now runs `longhaul folders NAME`, with `--add PATH` and `--remove PATH` (repeatable) or `--anywhere`, so a chat's Claude can run it after your yes in the chat. Other forms are refused.

### Changed

- **The output filter is off by default** (it was `shadow`). In a week of shadow measuring, `lossless` would have cut 0.35% of Bash output and `on` 1.24%. Unless `LONGHAUL_FILTERS` names `shadow`, `lossless` or `on`, the Bash hook now stops before it loads Longhaul, in Claude Code and in Codex alike. That saves about 90 ms on 4 in 10 Bash outputs. An unknown value now means off. The three modes work as before.
- **Claude Code 2.1.311 to 2.1.318 count as tested.** The doctor no longer warns about them. A week of real use on 2.1.311 (a terminal) and 2.1.318 (the VS Code panel) saw limits read, chats carried on, and a chat moved at a limit.

## 0.3.7 - 2026-11-06

A turn stopped by an API server error is carried on once in the VS Code panel, and the log audit's smaller fixes: short ids for `longhaul -r`, checkpoint saves a little over their caps, a calmer log, no 20 s hold for a rate limit that never stops the turn.

### Added

- **One retry after an API server error, in the panel.** When a turn stops on a `server_error` (72 times in two weeks, each after Claude Code's own retries), the panel waits a minute and, if nothing else happened in the chat, sends "The last turn stopped on an API server error. Carry on where you left off." Once per streak: if the retried turn stops the same way, it says so once and sends nothing more. Not in `longhaul pipe`; `LONGHAUL_API_RETRY=off` turns it off.
- **A server error is said in a notification elsewhere.** In a terminal chat, and in a panel chat without the retry, the StopFailure hook says "This turn stopped on an API server error; prompt again to carry on." once per stop.
- **`LONGHAUL_LOG=debug`** writes every line to `~/.longhaul/longhaul.log`. By default the log now leaves out reminder checks below the threshold and short panel jobs, which made up about a third of it. No line's text changed.

### Fixed

- **`longhaul -r 5ca8a797` works with a short id.** A short id (4 or more characters, any case) is expanded to the full one from the transcripts' file names in every account's projects folder, and said. Several matches or none are refused with exit 2, listing the matches. Before, the short id went to Claude Code as typed; Claude Code exited at once, and Longhaul took that for a crash and reopened it. A `--resume` that Claude Code refuses at once is no longer taken for a crash, and its lock file is removed.
- **A checkpoint a little over its caps is saved.** A text up to 10% over its 1,000-character cap is cut at a word and ends in "…", and a total up to 10% over 16,000 bytes is saved; the save's line says which. Further over, the refusal names every field over its cap, with its size, and keeps the state file, so Claude edits that field and saves again instead of writing the whole checkpoint again (40 refusals in two weeks, each a rewrite). A refusal for a value shaped like a credential still removes the file.
- **A rate limit Claude Code got past no longer holds your next message for 20 s.** The panel held its lines after any rejected `rate_limit_event`: 18 times with no stop after it. Now nothing is held while the account is already at its limit or a question or carry-on is open, and a hold ends as soon as the main thread replies or the turn ends with no limit stop.
- **The sign-in check waits 20 s instead of 10.** With no answer by then, a remembered answer under a day old that says the account was signed in as expected is used quietly. The terminal now keeps the same answers the panel does.
- **`longhaul remove NAME` clears that account's recorded limit and sign-in failure.** The usage ledger, the history and the account's folder are kept.
- **`longhaul add --repo PATH`** keeps a path that does not exist yet with the same note as `longhaul folders --add`.
- **An account whose folders include `/` is shown as "everywhere (its folders include /)"** in `longhaul folders`, `longhaul status`, the doctor and `/accounts`, not "only in /".
- **The panel's relay reads the account a chat runs on whole.** A change to `accounts.json` while a chat ran could, for a moment, name the wrong account to another thread (0.3.6).

## 0.3.6 - 2026-11-05

Where an account may be used can be changed, in `/accounts` and with `longhaul folders`, and an account used nowhere says why. Running chats see account and setting changes, and a carry-on is no longer cancelled by a line that was no reply. Trail-Code's map is no longer built by default.

### Added

- **An account's folders in `/accounts`.** Each account's page has a Folders part: "anywhere", or each folder it may be used in with **Remove**; a field to type a folder and **Add folder**; and **Anywhere**, which drops the list, while it has one. A folder may start with `~/`. The buttons run Longhaul's own command, one at a time, and the page shows the result.
- **`longhaul folders NAME`** says where an account may be used. `--add PATH` adds a folder (repeat it for more; `~` allowed and kept as written; one not made yet is kept, with a note), `--remove PATH` takes one off (matched by real path, so `~/work/` and a link to it count), and `--anywhere` drops the list. Removing the last folder drops the list too, so the account may be used anywhere no other account keeps. Other keys in `accounts.json` and the accounts' order are kept, and each change is one line in the log. An unknown name or a path that is not absolute changes nothing (exit 2). The plugin's `bin/longhaul`, which a chat's Claude runs, does not run it yet, so `/longhaul:manage` cannot; the buttons in `/accounts` and a terminal can.
- **`longhaul status --json` gives `kept_out_by`** for each account: for one with no list of folders, the accounts whose folders include `/`, which keep it out of every folder; `[]` for any other.

### Changed

- **Longhaul no longer runs Trail-Code's `trail init` by default.** The code index is CodeGraph's alone; `LONGHAUL_INDEX=all` adds Trail-Code, and `off` turns both off. Without `all`, Longhaul runs no `trail` command, neither an init nor a rebuild. Projects that already have a `.trail/` keep it, and Longhaul deletes nothing. In a measured test, a saved lesson kept a fresh session from repeating a mistake, and one line in the project's `CLAUDE.md` did the same for about 22% less. Trail-Code's telemetry is on for the whole machine by default.
- **`longhaul pipe`'s `moved` line** can carry `"why": "account_removed"` or `"account_not_allowed"`, for a move made while the session was idle, with no carry-on message.
- **The doctor no longer recommends Trail-Code** unless `LONGHAUL_INDEX=all`. It still warns when Trail's hooks in `.claude/settings*.json` run a `.trail/hook.cjs` that is gone.

### Fixed

- **A running chat sees account and setting changes.** The terminal, the VS Code panel and `longhaul pipe` read `accounts.json` and the switching mode only once, at launch. In real use, a chat waited hours for one account's reset while another had been allowed since; chats kept asking after `longhaul switch auto`; and one ran on an account removed since, with every prompt refused. Now each reads `accounts.json`, `config.json` and, in the panel, `vscode.json` again when they change: before each pick, limit decision, question and carry-on, and while it waits for a reset. In auto, a carry-on waiting for a reset goes at once when an account allowed there has room. In ask, a question about the first reset is asked again as a move. `--switch` and `LONGHAUL_SWITCH` still win. A file that cannot be read keeps what was read before, said once in the log.
- **A chat on an account removed, or no longer allowed in its folder, moves off it.** In auto it moves to an allowed account the next time it is idle. In ask or never it says so once, and closing and reopening the chat moves it. Such an account is never waited for or reopened on.
- **`longhaul remove NAME` names the chats still running on the account**, with their process, kind and folder, and says what will happen to them.
- **A carry-on is no longer cancelled, nor a question withdrawn, by a line that was no reply.** Only a top-level assistant message of the chat's own Claude counts, not a subagent's line, Claude Code's own `<synthetic>` one, an API error, or an assistant object inside another line. After a repeat stop, only a reply after it counts. Twice in one day, a carry-on scheduled for a reset was skipped this way.
- **An account used nowhere says why.** A folder an account's list names is kept for the accounts that name it, so an account with no list is used only where no list does. Beside accounts whose folders include `/`, it is used nowhere, and nothing said so: `/accounts` and `longhaul status` said "anywhere". Now `longhaul add` without `--repo` says it at once ("Max, Pro keep every folder (their folders include /), so Team will not be used anywhere until its folders are set: in /accounts, on Team's page, or with `longhaul folders Team --add PATH` (or take / off their lists)."), and so do `longhaul status`, `longhaul folders`, the doctor (⚠) and the account's line and page in `/accounts`.
- **The `--account` refusal says the real reason.** For an account with no list, refused where other accounts keep the folder, it said "its repositories field is not a list of absolute paths". Now: "Team may not be used in ~/code: ~/code is kept for Max, Pro (their folders include it)". The no-account line names `longhaul folders NAME --add` as a way out too.

## 0.3.5 - 2026-11-02

`longhaul doctor` names Trail-Code's hooks left with no map.

### Fixed

- **`longhaul doctor` says when Trail-Code's hooks have no map to run.** Trail-Code's init, which Longhaul runs in a project, writes hooks in the project's `.claude/settings.json` that run `.trail/hook.cjs`. When the `.trail/` folder is gone later (the folder made again, or no longer a git repository, where Longhaul builds no map), every one of those hooks fails in every chat there with "Cannot find module", and doctor said nothing. Now its code maps line marks it ✘, for the folder doctor runs in and for each project Longhaul ran Trail-Code in, with the command that builds the map again, or the hooks to remove. A project whose map is there says nothing. Doctor still only reads.

## 0.3.4 - 2026-11-01

In `ask`, a chat reopened on an account at its limit asks first, in the terminal and in the VS Code panel.

### Fixed

- **`longhaul -r <id>` asks before it waits at a limit, in `ask`.** A conversation reopened by id starts on the account it last ran on. When that account was at its limit, Longhaul waited for the reset, days for a weekly limit, without a word about another account that had room. Now it asks first: "Pro is at its weekly limit until Wed 23:01. Start this conversation on Max instead?" A yes opens it there, and the next `longhaul -r` starts there too. No, no answer, or no terminal waits for the reset as before, and q stops. Only an account that may be used in the folder and is signed in as expected is offered. In a folder kept for particular accounts, its own question still comes, once. `never` still waits, and `auto` still picks.
- **A VS Code panel chat reopened at a limit asks at once, in `ask`.** A chat reopened by VS Code (a reload, or its tab reopened) starts on the account it last ran on. When that account was at its limit, nothing asked until your first message failed. Now the question comes at once: "Max hit its weekly limit (resets Fri 02:00). Move this chat to Pro and carry on?" Until you answer, what you type waits; the panel's own requests, `/accounts` among them, still go through. **Move and carry on** opens the chat on Pro and sends what you typed there, with no carry-on message of Longhaul's; the next reopen starts there too. **Wait for the reset** lets it through, where it gets the limit's answer, and carries on by itself after the reset. When every account is at its limit, the first-reset question comes at once instead, and nothing waits. No answer moves nothing: what you typed waits until the limit resets, then goes on there. `never` and `auto` are unchanged, and so is a panel with `"switch_mid_session": false`.

## 0.3.3 - 2026-11-01

Longhaul's accounts get a screen of their own, `/accounts`, and the work goes on at a usage limit: the VS Code panel can ask you, and a chat can carry on by itself at the first reset. The status line says when a newer Longhaul is out.

### Added

- **`/accounts`: Longhaul's accounts on one screen, as `/mcp` shows its servers.** First a list, one line per account: its plan, its sign-in, its week's use or its limit, and where it may be used. Then `+ Add account` and `Settings`. The arrow keys move, Enter opens a page, and Escape or **Back** goes back. On an account's page: its 5-hour and week use with their resets, its limit, where it may be used, its folder and its email, masked (`y•••@example.com`), with **Sign in again** (or **Sign in**) and **Remove**, which asks first; its folder and sign-in stay. **Add account** has a form: the name, the email and the folders it may be used in. **Settings**: switching (`ask`, `auto` or `never`), the VS Code panel on or off, and forgetting the recorded limits. The buttons run Longhaul's own commands, one at a time. What you type in it goes to Longhaul's own command, not to Claude, and a sign-in opens in the browser: a password or a code is typed only there. On the phone it shows the list only. `/longhaul:manage` still does the same in words.
- **The VS Code panel asks at a usage limit, in `ask`.** The question shows at the top of `/accounts`, which tries to open by itself; when it cannot, a pop-up says to type `/accounts`. "Max hit its weekly limit (resets Fri 02:00). Move this chat to Pro and carry on?": **Move and carry on** or **Wait for the reset**. When every account is at its limit: "Every account is at its limit. Pro resets first, at 14:00. Carry on there then?": **Yes, carry on at 14:01** or **No**, and a yes carries on by itself a minute after that reset. No answer moves nothing. There is nothing to set: Longhaul stays in each panel chat to ask and to carry on, in every mode. `"switch_mid_session": false` in `~/.longhaul/vscode.json` turns that off; the panel then runs Claude alone, with no question, no carry-on and no move at a limit.
- **Carry on at the reset, in the panel.** In `auto`, with every account at its limit, the chat carries on without asking on the first account to reset; in `never`, on the same account at its own reset. A carry-on goes only to a chat that has been idle since the limit: when Claude Code's own wait, or you, carried on first, Longhaul sends nothing. The panel's status entry says `question: /accounts` while a question waits, and `carries on at 14:01 on Pro` while a carry-on waits (a minute after the reset, since a reset time is approximate).
- **`longhaul answer CHAT QID CHOICE`**, what the screen's buttons run to answer the question. It refuses a chat with no open question, another question's id, a choice the question does not offer, and a chat that has closed. The plugin's `bin/longhaul`, which a chat's Claude runs, refuses it: the question is yours to answer.
- **`longhaul status --json`**: the screen's data as one JSON object. The accounts, their sign-ins, limits and use, where each may be used, this chat's account, this folder's accounts, the switching mode, the VS Code panel's own mode (`panel_switch`, which `"switch"` in `~/.longhaul/vscode.json` can set apart; `Settings` says so) and whether VS Code runs Longhaul's wrapper. Emails are masked. It only reads; exit 2 when `accounts.json` cannot be read.
- **The status line says `update 0.3.4`** when a newer Longhaul is out, at the end of the terminal's status line and of the panel's status entry. It comes from the daily check's record: nothing new is sent. `LONGHAUL_UPDATE_CHECK=off` turns it off with the check.
- **A failed sign-in marks its account.** When a chat stops because its sign-in failed, Longhaul keeps that account's name and the time. `/accounts` shows "sign-in failed" and offers **Sign in**; `longhaul status` says "its sign-in failed at 14:05: run longhaul setup NAME --relogin". The mark goes at the account's next reply, or after a `longhaul setup` that signs it in.
- **Three new records under `~/.longhaul`**, each readable by you alone: `questions/` (the panel's open question and its answer), `waits/` (a carry-on waiting for a reset) and `sign-in-failed.json`. They hold account names, times and ids; never message text or an email.

### Changed

- **The terminal's `ask` offers the first reset.** With every account at its limit and another one resetting first, it asks once: "Every account is at its limit. Pro resets first, at 14:00. Carry on there then?" A yes waits for that account and carries on there; no, or no answer by that reset, waits for this account, as before.
- **The VS Code panel's wrapper stays in every chat.** Before, it stayed in only with `"switch_mid_session": true` in `~/.longhaul/vscode.json` or `auto` saved, and otherwise handed the chat to Claude: in `ask` and `never` nothing happened at a limit. Now only `false` turns it off; any other value keeps the default. `longhaul status`, `longhaul switch` and `longhaul doctor` say which, and name a value that is neither true nor false.
- **The panel's notification at a limit says `longhaul switch auto`** to move without asking, as the README does; when `"switch"` in `vscode.json` or `LONGHAUL_SWITCH` in VS Code's environment is what sets the panel's mode, it names that one instead.
## 0.3.2 - 2026-10-30

Longhaul runs in OpenAI's Codex, can be set up from the chat, and asks before it runs a chat on an account a folder isn't kept for. The README is now a step-by-step guide.

### Added

- **Longhaul in Codex.** Add Longhaul's repository as a Codex marketplace, then `codex plugin add longhaul@longhaul`, and trust its hooks once in Codex's `/hooks`. Codex reads its own manifest (`.codex-plugin/plugin.json`), its own hooks file and its own skills, never Claude Code's. In Codex:
  - **the checkpoint**: `$longhaul:checkpoint` saves the chat's state, and it comes back after a compaction, a resume or a clear;
  - **the context reminder** at 200,000 tokens, from the chat's own record; Codex compacts by itself, at 90% of the model's window, and the doctor says when;
  - **the guard** on the shell's reads (a whole `cat` or `nl` of a big file, a file read again unchanged), its notes shown as Codex's warnings;
  - **the output filter**, in shadow: it only logs;
  - **Auto Model** logs each sub-agent's type, model and effort, and changes nothing;
  - where the project has a CodeGraph index and `codegraph` is installed, Claude is told to use `codegraph explore`.

  Codex does not get the status line, the display's pop-ups, Longhaul's own compaction, the Advisor, or a sub-agent's model lowered.
- **`longhaul inspect --agent codex [ID|PATH]`**: a Codex chat's report, from its rollout: requests and tokens by kind and model, sub-agent chats, context growth and compactions, tool calls, searches and reads, files read again, the guard's catches and the filter's log. **`longhaul usage`** shows Codex's allowance after the Claude Code accounts. **`longhaul doctor`** has a Codex line: each Codex folder's chats, the version, and from its `config.toml` whether hooks are on, Longhaul's plugin installed and enabled, its hooks trusted (checked the way Codex computes them), the MCP servers for the code index, where Codex compacts, and whether its sandbox lets a checkpoint save write `~/.longhaul`, with the line to paste if not (Longhaul never writes Codex's config). Of Codex it reads only `sessions/` and those settings, never `auth.json`; of a chat only types, numbers, names and file paths, never what was said.
- **`/longhaul:manage`: set Longhaul up from the chat.** Ask in your own words; Claude shows the exact command and what it changes, and runs it only after your yes. From a chat: add, sign in again or remove an account, the switching mode, the subagent models, the VS Code panel on or off, the status line, Claude Code's auto-update for Longhaul, clearing the recorded limits, allowing a chat, and uninstalling (with `--purge` only after it says that this deletes `~/.longhaul`). Starting a chat, the trials and the Advisor's probe record stay in a terminal.
- **`longhaul switch [ask|auto|never]`** shows or sets the switching mode.
- **`longhaul allow ID [--account NAME]`** lets one chat's prompts through for 30 days in a folder kept for other accounts, where the account check refused them. The refusal names it, and it runs in a terminal or from another chat (the refused chat cannot reach its own Claude).
- **The terminal asks before it runs a chat on another account** in a folder whose own accounts are all at their limit; on a no, or with no answer, it waits for their reset.
- **The hook budget.** `longhaul doctor` has a Hooks line: how many hooks each source (your settings, the project's, each plugin) adds to each event, and Longhaul's own hooks' measured time against their 100 ms budget. `/longhaul:inspect` has a Hook times section, from what Claude Code recorded of each run.
- **`longhaul vscode on --yes`**, to change VS Code's settings without a terminal.

### Changed

- **The README is a guide**: install, check, day to day, more than one account, from the VS Code chat, Codex, settings, update and remove, and troubleshooting.
- **In `ask` mode the terminal never moves a chat early**: it asks at the limit. To ask early it would have to close Claude first.
- **Longhaul adds about 509 tokens to every session's context**, its four skills' descriptions (it was about 400 with three).
- **A time a week or more away shows its date**, `24 Nov 06:29`, not a weekday that could be any week's. A time that cannot be shown is `?`.
- **The README says Auto Model's effect is not measured yet.** The trial that was to measure it was stopped early.

### Fixed

- **A chat open twice no longer misleads the VS Code panel.** When the same chat ran in the panel and, as a plain `claude --resume`, in a terminal on another account, the terminal copy's limit stop was taken for the panel's account: that account was recorded as limited and the chat was left where it was. The panel now acts only on a stop its own Claude showed, and says the chat seems open twice.
- **`longhaul vscode on` without a terminal** stopped with an error; it now needs `--yes` there and changes nothing without it.
- **`longhaul uninstall`** names `longhaul-advisor` among the plugins to remove, first, where it is installed.
- **The launcher is recognised by its second line**, its name and version after a `#!` line of any length. Before, a file of your own that mentioned it in its first 200 bytes was taken for it, so setup could write over it and uninstall remove it.
- **`longhaul statusline uninstall`** after `settings.json` was deleted and made again no longer puts back an older install's line.

## 0.3.1 - 2026-10-27

Two small fixes after 0.3.0.

### Fixed

- **`longhaul setup` names `longhaul statusline install`.** With no second subscription, its last line still said to point the status line at `~/.local/bin/longhaul statusline` in `settings.json` by hand. Since 0.2.9, `longhaul statusline install` does that, with a backup.
- **The README gives the VS Code panel's install.** Step 1 gave only the lines typed in a terminal. It now gives the panel's way too: type `/plugins`, add Longhaul's repository in the Marketplaces tab, then install Longhaul from the Plugins tab. It also gives the extension's install link.

## 0.3.0 - 2026-10-27

The token layer: where a session's context costs more than its size, a checkpoint that keeps the thread, and an output filter measured before it cuts anything.

### Added

- **The output filter, in shadow.** A `PostToolUse` hook on Bash can hand Claude a shorter output. `LONGHAUL_FILTERS` sets how far it goes:
  - `shadow`, the default: it changes nothing, and logs by size alone what each level would cut;
  - `lossless`: colour codes, progress redraws and repeated lines go, and grep's matches are grouped by file. Nothing is lost;
  - `on`: it also leaves out passed tests, install and build progress, and the middle of a long output. The whole output is saved first under `~/.longhaul/outputs` (private, for 7 days), and one line says where;
  - `off`.

  Files Claude asked to read, diffs, and a format the user chose are never touched. It steps aside when RTK's own hook is installed. After a Bash call with 1,500 characters of output or more, the hook adds about 90 ms on a quiet Mac; shorter output costs a Python start only. `/longhaul:inspect` replays a chat's Bash output through both levels. On the author's two largest chats, `lossless` would cut 0.6% of Bash output and `on` about 1%. After about a fifth of the outputs `on` would have cut, Claude's next calls needed what it left out, so `on` stays off.
- **Checkpoint 2.** Four more lists: the user's own words (`owner_said`), the facts found (`facts`), what failed (`tried_failed`), and the files and lines the next step needs (`working_set`).
  - A checkpoint can be 16,000 bytes. About 9,000 characters come back after a compaction, most needed first, with a line naming what stayed in the file.
  - A fact or a working-set entry naming a file that changed since is marked.
  - The save says how many of the last checkpoint's own words and facts are missing, so they are carried over, not lost.
- **`/longhaul:inspect` shows where the context cost more than its size:**
  - the input cost after caching;
  - the cache written again, and why: a tool call or idle time past the cache's lifetime, a message after it, or a changed prefix;
  - large cache writes;
  - files read again after a compaction, by `Read`, or by `cat`, `head`, `tail`, `nl` or `sed` in Bash;
  - the text hooks added;
  - the size of MEMORY.md and the CLAUDE.md files, and the paths they name that are gone;
  - the output filter's replay and log.
- **Advice for a subagent that waits too long.** A subagent's prompt cache lasts 5 minutes. The guard tells a subagent whose Bash call could outlast it (a timeout over 270 s, or a long sleep or wait loop) to run it in the background and check back. This is advice only, in block mode too.

### Changed

- **A checkpoint that uses the new lists is saved as `schema_version` 2.** A Longhaul before 0.3.0, such as another account's older copy, does not put it back, and logs why. A checkpoint with only the old lists is saved as before.
- **Longhaul adds about 400 tokens to every session**, up from about 377: the checkpoint skill's description names the new lists.

### Fixed

- **A failed hook could write a tool's output into the log.** The log kept the error's text, which can hold the hook's input. It now keeps the error's type alone.

## 0.2.9 - 2026-10-27

One install, and the reminder that keeps the thread fires after every compaction.

### Added

- **The terminal command without a git clone.** `longhaul setup`, run from the installed plugin, writes a small launcher at `~/.local/bin/longhaul` that runs the newest Longhaul Claude Code has installed (the `installPath` in each Claude config folder's `installed_plugins.json`), so it survives plugin updates. If the plugin is gone it says so in one line: reinstall it. `longhaul doctor` prints the exact line to run. A git clone with `python3 longhaul.py setup` still links the command to the checkout, for working on Longhaul itself.
- **`longhaul statusline install` and `uninstall`.** Run in a terminal: it backs up `settings.json` beside itself, asks before replacing a status line you already have, test-runs the command and puts everything back if it fails. `uninstall` puts the old status line back. Longhaul never runs either on its own; `longhaul doctor` names `statusline install` as the step when the status line is not Longhaul's.
- **`longhaul uninstall`, with `--dry-run`.** Lists what Longhaul put outside the plugin (the launcher, the status line, the VS Code wrapper, the auto-update flag) and, without `--dry-run`, asks and removes them; `~/.longhaul` stays unless `--purge`. It then says what stays and how to remove it: the plugin, the code index's lines in `.git/info/exclude`, Trail's hook.
- **A log line for each compaction.** A `PreCompact` hook writes one line to `~/.longhaul/longhaul.log`: whether you, Claude Code or Longhaul compacted, and how old the checkpoint was. It never blocks a compaction. `longhaul doctor` prints a "# Compact instructions" block to paste into your CLAUDE.md, so Claude Code's own summary keeps the thread too; Longhaul never writes CLAUDE.md.
- **Why the context reminder fired or not.** Each prompt adds one `reminder check:` line to the same log: the context size read, the threshold, and fired or the reason it did not. Numbers and codes only.

### Changed

- **The Advisor is its own plugin, `longhaul-advisor`,** in the same marketplace: `/longhaul-advisor:advise` and the `longhaul-advisor:advisor` agent. Longhaul alone now adds about 377 tokens to every session, down from about 653; `longhaul-advisor` adds about 291 more where it is installed, and installs Longhaul with it. The experiment stays off under its own rules. A 0.2.8 session's `longhaul:advisor` is still checked as the Advisor.

### Fixed

- **The context reminder went quiet after a compaction.** It is said once per 200k crossing, and the crossing already said survived a compaction; it was forgotten only when a prompt-time reading fell below 100k, which in a long autonomous turn never came. So the 200k crossing after a compaction was skipped and the context grew to 400k before the next save and compaction. It is now forgotten at each compaction.

## 0.2.8 - 2026-10-27

Longhaul hears Claude Code's own word when a turn stops or a chat ends.

### Added

- **Claude Code's own signals that a turn stopped.** Two new hooks: StopFailure, which Claude Code runs when a turn ends on an API error, and its Notification for a wait at a claude.ai usage limit (2.1.234 and later). For the main conversation each logs one line and keeps the error's type or the wait's moment, and the time, in `~/.longhaul/stops.json`; never the error's text or the notification's message. Where you have to act, the display shows a pop-up: a rate or usage limit, a failed sign-in, a billing error, an account on hold, a limit that reset while the computer slept (press Enter to carry on), or Claude Code no longer waiting. `/longhaul:inspect` counts them under Failures. The terminal `longhaul` also takes a `rate_limit` stop for a limit stop when the account's own status-line reading shows it at its limit, with that reading's reset time and kind, beside the transcript fields it read before, which Claude Code does not document; with the account not at its limit it is a passing rate limit, logged and left to Claude Code. When Claude Code says it stopped waiting at a usage limit without carrying on, the terminal `longhaul` acts at once on a limit it already has, instead of waiting up to 30 seconds while Claude Code's status still says busy; with no limit seen yet, that word is a limit stop only when the account's reading shows it at its limit, as for `rate_limit`. Claude Code starts no wait of its own in a Remote Control session, which a terminal `longhaul` chat is by default, so there that word comes only after a wait you picked from `/rate-limit-options`, or after repeated hits. The VS Code panel and `longhaul pipe` read Claude Code's stream as before, and the other types, a wait that started or a limit that reset, decide nothing.
- **A normal end told from a crash by Claude Code's word.** A SessionEnd hook keeps why each session ended (`clear`, `resume`, `logout`, `prompt_input_exit` or `other`) and when, nothing else. The terminal `longhaul` no longer reopens a chat that exited with an error code after Claude Code recorded that you closed it at its prompt or signed out; any other non-zero exit is still a crash. The hook keeps within Claude Code's 1.5-second budget for SessionEnd.

### Changed

- **The plugin's description leads with keeping the thread.** `/plugin` showed "See where your Claude Code sessions' tokens go, and stop the waste; keeps long sessions running across your own subscriptions, opt-in." It now shows "Keep the thread in long Claude Code sessions: Claude saves where it is, Longhaul compacts, and the work picks up after a compaction, a resume or /clear. Shows where the tokens go.", and the README opens the same way. Moving a chat to another of your own subscriptions is unchanged and still opt-in; the README's table and the wiki describe it.
- **The model guide names Fable, narrowly, and a step up after two failures.** Claude was told `haiku`, `sonnet` or `opus` for each subagent. The guide now adds `fable` only for a decision that is hard to undo, the review before a release, or a problem Opus has failed at twice, at most one Fable run per task and with the reason said; and when a run's work fails its tests twice, the next run starts one model higher, not again on the same one. Longhaul still never raises a subagent's model itself, and a cap (`longhaul models cap opus`) still lowers a Fable call. In a models trial only the guided half gets the guide.
- **Checked on Claude Code 2.1.310.** A live test at a real weekly limit on 2.1.310 saw the limit stop, the question, and a yes carry the chat on on the other account; Claude Code's StopFailure `rate_limit` fired in the same second as the transcript's line, and no quota notification did. `longhaul` no longer says 2.1.304 to 2.1.310 are unchecked.

### Fixed

- **The README said the code index is off until you turn it on.** It has been on by default since 0.2.2, where CodeGraph or Trail-Code is installed; `LONGHAUL_INDEX=off` turns it off.
- **`--account` naming an account at its limit says so.** It started the chat on another account with no word of why; it now says the account is at its limit until its reset and that it is picking another.

## 0.2.7 - 2026-10-26

Long subagent runs are told to wrap up.

### Added

- **A reminder for long subagent runs.** Subagents were most of the cost on the owner's real work, and the costly runs were long ones: each request re-reads the subagent's whole, growing context (one run made 355 requests at 466k tokens each). When a subagent's own context passes `LONGHAUL_SUBAGENT_AT` (150,000 tokens unless set; `off` turns it off), Longhaul tells that subagent, at its next file read or shell command, to finish the step it is on and report back what is done, what is left and what the next agent needs, so the main conversation can hand the rest to a fresh one. Once per multiple per run, and the count starts again after the subagent's own compaction. Logged with the agent type and size; `longhaul doctor` shows the setting and `/longhaul:inspect` how many subagents were told.

## 0.2.6 - 2026-10-25

### Fixed

- **A VS Code tab no longer opens a chat a terminal is running.** Longhaul refused to resume in a terminal a chat open in the VS Code panel, but not the other way round: a tab reopened a chat a terminal `longhaul` still ran, and both wrote to it. The panel now refuses too, says where the chat is open and to close it there first. Both checks read Claude Code's records of its processes, in every account's folder.
- **The reminder also asks Claude to save before it ends its turn.** A reminder late in a long, unattended turn was saved only at the next prompt, hours later, so auto-compact waited as long. The line still keeps saves out of the middle of an edit or a test run.
- **A model pick is "guided" only where the guide was given.** In a models trial's unguided half, a call that named its model was logged `(guided)`, so the trial would have credited the guide; it is now `(its call)`.
- **The doctor names a terminal chat's own conversation.** For a chat started outside Longhaul it said "start it with `longhaul -c`", which in a folder with two chats could resume the other one. It now reads Claude Code's record of the process (its `sessionId` only) and says `longhaul -r ID`. The same record shows a conversation open in two chats when no `--resume` names it.

### Changed

- **The README says that each account is its own claude.ai sign-in**, so a chat that moves to another account takes that account's connectors and artifacts, not the first one's.

## 0.2.5 - 2026-10-25

Claude picks each subagent's model by how hard its job is, and Longhaul tells you more of what it does.

### Changed

- **Auto Model picks by the task, not by a table.** At each start, compaction, `/clear` and resume, Longhaul gives the main conversation a short guide: Haiku for lookups and small mechanical edits, Sonnet for ordinary implementation, tests and routine reviews, Opus for design, hard debugging, security review and work across many files; Sonnet when unsure. Claude then sets each subagent's model itself. Longhaul reads no task text. Every pick is logged (`models: TYPE picked MODEL (guided)`, or `(its own)` or `(inherited)`). `guide` is the new default mode; the per-type table stays as `longhaul models on`. `longhaul models cap MODEL` keeps every subagent at or below a model. A models trial now compares guided chats against unguided ones, with subagent cost by model and a redo count.
- **`/longhaul:inspect` shows subagents by agent type and model**, with runs, requests, cache reads and the API-price equivalent, so you can see what ran where.

### Fixed

- **The reload line after a compaction, a /clear or a resume too.** A long chat updated under it never starts again, so the line telling it to type `/reload-plugins` now also comes at those moments.
- **An old checkpoint is said to you.** When Longhaul puts back a checkpoint six hours old or more, you are told its age, in the chat and as a pop-up, so a stale one is not followed unseen.
- **The first chat's line counts its quick checks** ("7 of 8 quick checks pass"), so it is not read as the doctor's own count.
- **Auto-compact after a reload.** When the plugin's module had just loaded (a chat's start, or `/reload-plugins`), its first turn only marked where Longhaul's log ended, so a reminder and the save in that same turn were missed and nothing compacted, as in the first live check. Its first turn now also reads the last fifteen minutes of the log; its own `autocompact:` line keeps a replay from compacting twice.

## 0.2.4 - 2026-10-25

The context reminder keeps working through a long conversation and now compacts it, work folders stay on the work account, and the guard shows what it does.

### Added

- **`longhaul doctor`, and `/longhaul:doctor` in any chat.** A read-only checklist of what is set up and what to do next, one line each with ✔, ✘ or ⚠ and the next step: the plugin and the terminal command and their versions, Claude Code's version, updates, the status line, the VS Code panel, accounts (two accounts with the same email are one subscription, so a switch between them never helps), the chats running now and any outside Longhaul or on the wrong account with how to fix each, the code maps, and each feature's switch. The first chat after an install or an update says how much is set up and points to it. The in-chat command list now admits `doctor` alone, as it admits `inspect` and `status` (the owner, 2026-10-25).
- **Word of a newer Longhaul.** Once a day Longhaul asks GitHub for its latest release, sending nothing but the request, in the background so no chat waits for it; a chat's start then says when a newer version is out, with the update steps, or when a newer one is installed than the chat runs (type `/reload-plugins`). `LONGHAUL_UPDATE_CHECK=off` turns the check off. `longhaul update [status|on|off]` shows the versions and turns Claude Code's own auto-update on or off for Longhaul, asking first and keeping a copy of the file.
- **Auto-compact after a reminder's save.** When the context reminder has fired and Claude has saved its checkpoint, Longhaul runs `/compact` once at the end of that turn, so the conversation goes on from a small context and the checkpoint comes back right after. It is logged, shown as a pop-up, and done at most once per reminder and once in ten minutes. `LONGHAUL_AUTO_COMPACT=off` turns it off. It works through Claude Code's plugin modules: a headless run showed it compacting; the terminal and the VS Code panel are checked live.

- **A chat on the wrong account is stopped in a folder kept for another one.** A new prompt hook, `longhaul account-check`, refuses each prompt in a folder that `accounts.json` keeps for some accounts (their `repositories`) when the chat runs on any other account, by its `CLAUDE_CONFIG_DIR`. Nothing is sent, and the line says how to fix it: close the chat and open it again, so it starts on the right account. It is logged, and the Longhaul display shows it. This catches a chat whose process began before Longhaul was set up, as two VS Code chats in a work folder did. Whatever the hook cannot read lets the prompt through.
- **The guard shows what it does.** Each read it flags, advised on or refused, is one line in `~/.longhaul/longhaul.log` with the file's path and size, never its content, and the Longhaul display shows a pop-up for this chat's flags. It still advises only Claude by default.

### Changed

- **A code map folder that git doesn't ignore goes into the repository's local exclude.** When Longhaul builds a CodeGraph or Trail-Code map in a repository that doesn't ignore `.codegraph/` or `.trail/`, it adds the folder to `.git/info/exclude`, which is never committed, and logs it. Before, the new folder showed as untracked in `git status`.
- **A trial counts long chats too.** A chat begun before a trial's start now counts from the start onward, only its lines inside the trial, and stays in its half for the whole trial. `longhaul trial status` and `report` say how many began before.

### Fixed

- **The display's context size.** The status entry's "context Nk" added up every request of a turn, so a turn of several requests showed several times the real context. It now shows the live window, as Claude Code's own status line does.
- **The context reminder starts counting again after a compaction.** Before, each threshold was said once per conversation for good, so a conversation reminded at 800,000 tokens and compacted near 968,000 was never reminded again. Now, once the context falls more than one threshold below the last reminder, or under half the threshold (as after a compaction), it is reminded at 200,000, 400,000 and so on of the new context. A drop smaller than that, as when Claude Code clears old tool results, changes nothing.

### Changed

- **`LONGHAUL_ADVISOR_VERSION_TIMEOUT`** sets how long the Advisor's gate waits for `claude --version`: 2 seconds unless set, as before.

## 0.2.3 - 2026-10-24

Longhaul shows itself inside Claude Code, the VS Code panel included.

### Added

- **The Longhaul display.** A small module the plugin loads beside its hooks, `hooks/display.ts`. VS Code's Claude panel shows no status line and no hook message, so until now nothing Longhaul did was visible there.
  - **A status entry:** the account the chat runs on, its 5-hour and weekly allowance when a fresh reading exists, and the context size after each turn, as `personal-1 · 5h 62% · week 71% · context 180k`.
  - **A pop-up for each event:** a checkpoint saved, a checkpoint brought back after `/clear`, the context reminder, a move to another account at a usage limit, and a code index starting to build.
  - **It only reads** `~/.longhaul` (`accounts.json`, `usage/`, and the new lines of `longhaul.log`) and sends nothing anywhere. Any failure shows nothing.

## 0.2.2 - 2026-10-23

The code index builds itself, and subagents' models can be chosen per agent type.

### Added

- **Auto Model for subagents.** `longhaul models TYPE MODEL` keeps a table of agent type to model in `~/.longhaul/config.json`, and Longhaul applies it to every subagent call, in VS Code and the terminal.
  - **It only lowers a model.** The model a call would run on is its own, else its agent definition's, else `CLAUDE_CODE_SUBAGENT_MODEL`, else the main conversation's. The table's model is used when it is cheaper.
  - **It never touches** an Advisor consultation, a forced model, or an unknown one.
  - **Where it applies:** `longhaul models trial`, the default, means only in a models trial's "routed" arm; `on` means everywhere; `off` means nowhere.
- **A trial of the models table.** `longhaul trial start --kind models` runs "routed" against "usual" with the same rule as the checkpoint trial.

### Changed

- **The code index is on by default.** At a new session's start, in a git work tree with no map, Longhaul starts `codegraph init` and `trail init` in the background, where they are installed. Trail's init also writes a hook into the repository's `.claude/settings.json`. `LONGHAUL_INDEX=off` turns this off. Whether the index saves tokens is not yet measured.

## 0.2.1 - 2026-10-23

Setup that does the work for you, and accounts kept to their own folders.

### Added

- **A guided `longhaul add`.** With no arguments, in a terminal, it asks for each part of an account and explains it. Then it shows a summary to confirm, opens the browser sign-in, and asks whether to add another. The one-line form is unchanged.
  - The parts: the name, the email, where its sign-in lives (a new folder is offered when the default already exists), and the folders it may be used in.
  - With two accounts or more, it asks once whether to switch accounts by itself at a usage limit, and keeps the answer in `~/.longhaul/config.json`. The terminal and the VS Code panel both read it. `--switch`, `LONGHAUL_SWITCH` and `vscode.json` still override it.
  - It offers to set up VS Code's Claude panel too.
- **`longhaul vscode [on|off]`.** Points VS Code's Claude panel at Longhaul's accounts, or back to its own sign-in. It edits VS Code's user settings itself, as VS Code writes them: comments and trailing commas are kept, one line is added or removed, a copy of the old file is kept, and nothing changes without a yes.
- **`longhaul status` says where each account may be used:** "only in …" or "anywhere". It adds a line for the current folder naming the accounts it may use, or saying that none may.

### Changed

- **A folder an account is limited to is reserved for it.** Only the accounts whose lists name a repository, or a folder above it, are used there; an account allowed anywhere is not. A work account's folders therefore never use personal tokens, and at its limit Longhaul waits for its reset instead of moving the work. Elsewhere, the accounts allowed anywhere are used, as before.
- **The context reminder also has the model tell you, in one line, when it saves the checkpoint.** The VS Code panel does not show the reminder's own message.

## 0.2.0 - 2026-10-23

Measure first, then act: tokens by model, a reminder that keeps sessions short without losing the thread, a trial that tests whether it saves anything on real work, and the Advisor experiment, built and off.

### Added

- **Tokens by model in `inspect`.** Input, cache write, cache read and output per model, for the main conversation and the subagents apart, as `model_tokens` records in `--json`.
- **The context reminder.** When a conversation's context passes 200,000 tokens, and each further 200,000, you see one line suggesting `/longhaul:checkpoint` then `/clear`, and the model is asked to save a checkpoint itself at its next natural stopping point. It is also delivered during unattended work, through the guard's hook on `Read` and `Bash`. It is said once per threshold per session. `LONGHAUL_CHECKPOINT_AT` sets the threshold, and `off` turns it off. This is a new `UserPromptSubmit` hook.
- **The checkpoint comes back after `/clear`.** It comes back once, when it was saved in the same folder within the last 6 hours (`LONGHAUL_CHECKPOINT_CARRY_HOURS`; `0` or `off` turns this off), with a line saying where it came from. The save records the folder and time beside the checkpoint, never its text. The checkpoint skill may write its state file without a permission prompt.
- **The trial.** `longhaul trial start`, `status`, `rate`, `report` and `stop` run a two-week A/B of the checkpoint habit on your own work. Each new session is assigned at random to "usual" (no reminder) or "habit", and a session continued after `/clear` keeps its arm. `report` applies a rule written in advance and says "saving shown" or "no saving shown". `rate` is a blind list for scoring finished tasks 1 to 5.
- **Search and the code index.**
  - `inspect` counts searches (calls, chains, big results) and says whether a CodeGraph or Trail-Code map was seen or used.
  - The guard's startup note names a project's CodeGraph index, and a nudge at 20 searches points at it.
  - With `LONGHAUL_INDEX=on`, Longhaul runs `codegraph init` or `trail init` in the background where the program is installed and the repository has no map. Opt-in, and never installed by Longhaul.
- **Accounts restricted to repositories (advanced).** `longhaul add NAME EMAIL --repo PATH` (or `"repositories"` in `accounts.json`) uses an account only in those repositories. Outside them it is never started, resumed or moved there, and with no account allowed, Longhaul refuses to start, or the VS Code panel refuses the chat.
- **The Advisor experiment, off.** A stronger model, read-only, reviews the work at four decision points through `/longhaul:advise`. It is off unless you turn it on with three steps: a capability probe recorded for your Claude Code version, `longhaul advisor enable` run in your own terminal, and `LONGHAUL_ADVISOR=experiment`. A hook checks every consultation and denies what it cannot check; it enforces caps per task and per session, by advisor model. `inspect` shows the consultations and their tokens. Two hooks on subagent calls, messages and workflows, and a note on each prompt while the experiment is on.

### Changed

- **The code index is looked for only from the session's folder up to its git work tree's top, never in the home folder or above.** CodeGraph's `~/.codegraph` and Trail's `~/.trail` no longer make every project look indexed.
- **An `accounts.json` that cannot be read refuses instead of falling back to one unrestricted account.** `longhaul` and `pipe` exit 2 with the reason, the panel refuses the chat, and `status` shows it. A missing file works as before.
- The hooks now number eight.

### Known limits

- **No token saving has been shown yet.** The guard's two controlled runs showed none; block mode cost 3.5 times the baseline on a task that needs whole files. The trial exists to measure the checkpoint habit on real work. Its cost figure uses per-model prices fitted from Claude Code's own estimates.
- **The reminder** reaches the model on your prompts and on `Read` and `Bash` calls only.
- **The checkpoint carry** uses the folder the save ran in, and its write permission is not yet seen in a live run.
- **The Advisor:**
  - it has been probed on Claude Code 2.1.307 only, and the VS Code extension's bundled 2.1.304 is refused;
  - in the benchmark's automatic runs the executor never consulted on its own, and the note meant to change that is not yet retested;
  - if its check cannot run at all, the call goes ahead, and the advisor's own refusal is the model following its instructions;
  - an executor that sets out to get around it could.
- **The advanced account switching** is still unproven at a real limit.

## 0.1.0 - 2026-10-21

The first release: a Claude Code plugin and a terminal command, in one Python file (plus a two-file VS Code launcher) with no dependencies, that show where a session's tokens go and stop the waste. Account switching ships opt-in.

### Added

- **The usage report.** `longhaul inspect [ID|PATH] [--json]` reads one conversation's transcript and its subagents' and reports requests per model; tokens by kind (input, cache write, cache read, output); context growth and compactions; the cache; the largest tool outputs; calls and output per tool; files read again and searches repeated with nothing changed in between; what the guard caught; tool and API errors. Numbers only, each heading named with its source and how sure it is. `--json` gives one record per number. `/longhaul:inspect` shows the report inside the session.
- **The status line and the ledger.** `longhaul statusline`, set in your own settings, shows the account and its 5-hour and 7-day allowance with the reset times, and records each reading's context, cache and API-price cost in a ledger that `inspect` reads. `longhaul usage` shows it per session and per account, a session named by its `--name` label or by its project folder and short id, never by a word of the conversation. `python3 longhaul.py setup` links `~/.local/bin/longhaul` for the status line, with or without a second subscription on the list.
- **The guard.** A `PreToolUse` hook on `Read` and `Bash` that catches a file read in full again unchanged, a whole read of a file over 20,000 bytes, and a bare `cat` of one. Warn mode, the default, lets the call run and tells the model; `LONGHAUL_GUARD=block` denies it and names the narrower call; `off` does nothing. It fails open: on any error, and after 5 seconds, the call runs. A `SessionStart` hook forgets the session's reads after a compaction or a clear.
- **The checkpoint.** `/longhaul:checkpoint` saves the model's own structured state (goal, next action, decisions, done, in progress, blocked, changed files, verification) through `longhaul checkpoint save`; a `SessionStart` hook puts it back after a compaction or a resume, with its age and which of the named files changed since. The file is private (0600), capped, and a save that holds anything shaped like a credential is refused.
- **The plugin.** `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` (the repository is its own marketplace), `hooks/hooks.json`, the two skills, and `bin/longhaul`, a shim that runs only `inspect`, `usage`, `status`, `checkpoint save` and `-h` from inside a session. Try it with `claude --plugin-dir`, or install it from the repository's own marketplace as `longhaul@longhaul`.
- **The supervisor (advanced, opt-in).** `longhaul` runs `claude` in your terminal with Remote Control on and watches it. At a usage limit it asks before moving the conversation to another of your subscriptions (`--switch ask`, the default), moves without asking (`auto`), or waits for the reset (`never`). Where no one can be asked, `longhaul pipe` and the VS Code panel, ask acts as never, and a move needs `auto` and the front end's own consent (`--swap`, `switch_mid_session`). A conversation resumed by id starts on the account it last ran on in ask and never, unless `--account` names another (a panel chat too, when it was reopened by id; a panel chat that was new keeps its place once the status line or the relay has recorded it). It reopens the conversation after a crash or a lost Remote Control link, and stops after a few. `longhaul add`, `setup`, `remove`, `status` and `clear` manage the accounts.
- Every numeric `LONGHAUL_*` setting survives a typo: the default is used and `longhaul status` names the setting ignored.
- The tests ship with the code, with a GitHub Actions workflow that runs them on macOS and Linux, on Python 3.10 and the latest 3.x, and runs `claude plugin validate --strict` without failing the build.

### Known limits

The guard checks a whole `Read` and a bare `cat` only: a `Read` with a large `limit` is a part and gets past block mode, and `head`/`sed` dumps are not covered. `inspect`'s "Read again" does not see files changed through Bash. `/clear` gives the session a new id, so the checkpoint does not come back after a clear; it comes back after a compaction and a resume, whole and however old, up to about 2,500 tokens each time (the text is kept under 10,000 characters). The hooks add 87–94 ms to every `Read` and `Bash` call. In the advanced feature, the question at a real limit has been seen only against a fake Claude, Claude Code 2.1.304 is untested at a limit, a real crash's exit code has not been observed, and the lock files in `locks/` stay (empty; the OS releases the lock).
