<div align="center">

# Claude Session Tidy (claude-session-tidy)

### Your sidebar conversations get proper titles and groups; you just take a look on one page

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
![Claude desktop app](https://img.shields.io/badge/Claude_desktop_app-Code_tab-orange)
![UI language](https://img.shields.io/badge/UI-繁中%20%7C%20English-green)

[繁體中文](./README.md) · **English**

</div>

> Translated from the Traditional Chinese version. If the two differ, the Traditional Chinese page is authoritative.

Once you have lots of conversations in the Claude desktop app (Code tab), the sidebar fills up with “New chat” and titles that say nothing. These tools use **scheduled tasks** to tidy it up regularly: they rename conversations by your rules, sort them into groups, mark the unfinished ones, and put the results on a **review page** where you confirm, fix or delete them.

<p align="center"><img src="docs/images/review-en.jpg" width="640" alt="Illustration: the session review page listing conversations the task changed, with Confirm, Fix and Delete buttons"></p>
<p align="center"><sub>Illustration (example data): the session review page</sub></p>

---

## Why you need this

Every task in the Claude desktop app becomes another conversation. After a while the sidebar holds dozens or hundreds of “New chat” entries and half-finished titles, and finding last week's unfinished work means opening them one by one.

Tidying by hand takes time and doesn't last: titles you fix today are a mess again next week, and which ones are finished lives only in your memory.

These tools turn tidying into a scheduled task: every week, the same rules rename, group and mark unfinished conversations for you. You spend a few minutes confirming or fixing on the review page; correct a mistake once and it won't happen again. For anyone who uses Claude for many different jobs and whose sidebar has got out of hand.

---

## Contents

| | Section | In one line |
|---|---|---|
| 1 | [What's inside](#1-whats-inside) | A rules file, two scheduled tasks, one review page |
| 2 | [Requirements](#2-requirements) | Claude desktop app; each run uses some of your usage |
| 3 | [Install](#3-install) | Download → edit the rules → publish the page → create the tasks |
| 4 | [Settings](#4-settings) | UI language, rules path, page URL, groups |
| 5 | [How it works](#5-how-it-works) | Regular tidy-up, review on the page, apply right away |
| 6 | [Scope](#6-scope-whats-not-included) | Prompts and page included; nobody's conversations |
| 7 | [Remove or modify](#7-remove-or-modify) | Turn off the tasks, change the rules |
| 8 | [FAQ](#8-faq) | Will it delete my conversations? |
| 9 | [Maintenance and issues](#9-maintenance-and-issues) | Occasional updates; reports welcome |
| 10 | [License](#10-license) | MIT |
| 11 | [Changelog](#11-changelog) | What changed in each update |

---

## 1. What's inside

<p align="center"><img src="docs/images/architecture-en.svg" width="720" alt="Architecture: how you, the task and the page connect"></p>

| Part | Files | In one line | UI language |
| --- | --- | --- | --- |
| **Rules file** | [`rules/`](rules/) | Your groups, title format and tags; both tasks follow it | 繁中・English |
| **Tidy-up task** | [`skills/tidy-session-titles/`](skills/tidy-session-titles/) | Regularly (e.g. Monday and Thursday evenings) tidies every conversation and writes the results to the page | 繁中・English |
| **Apply task** | [`skills/apply-session-review/`](skills/apply-session-review/) | Run manually: applies the fixes and deletions you picked on the page right away | 繁中・English |
| **Review page** | [`web/session-review.html`](web/session-review.html) | See the results and press Confirm, Fix or Delete | 繁中・English (switch at top right) |

---

## 2. Requirements

- **The Code tab of the Claude desktop app**: the tasks rename conversations, move them between groups and archive them, which only the app can do. Claude Code in a terminal or on the web can't.
- **A claude.ai account**: the review page is a private page (artifact) on claude.ai and keeps the results in its built-in database.
- **Uses some of your usage**: each run is one Claude conversation; the more conversations you have, the more it uses.

---

## 3. Install

Every step below has a picture. The screenshots show the app's Chinese interface; the red boxes mark what to click. In English the labels read roughly: 排程任務 = **Scheduled tasks**, 新增任務 = **New task**, 立即執行 = **Run now**.

### Step 1: Download

On this repo's page, click the green **Code** button, then **Download ZIP**. Unzip it somewhere you **won't move**, such as Documents.

<p align="center"><img src="docs/images/steps/00-download-zip.png" width="420" alt="GitHub page: click Code, then Download ZIP"></p>

If you use git, you can also:

```bash
git clone https://github.com/AcaciaCCC/claude-session-tidy.git
```

**You'll see**: a `claude-session-tidy` folder.

### Step 2: Make the rules your own

Open [`rules/rules.en.md`](rules/rules.en.md) and change the “Sidebar groups” and “Current tags” tables to what you want (they're only examples). Then open [`web/session-review.html`](web/session-review.html) and set `CONFIG.groups` at the top to the same group names:

```js
groups:["Work","Tools","Quick questions","Learning"],
```

**You'll see**: the group names in the rules file and the page match exactly.

### Step 3: Publish the review page

Open the Claude desktop app, start a new conversation, paste this into the prompt box and send it:

```text
Publish web/session-review.html as an artifact, declaring the db and user capabilities.
```

<p align="center"><img src="docs/images/steps/02-input-publish.png" width="640" alt="The Claude desktop app's prompt box with the publish sentence pasted in (Chinese example)"></p>
<p align="center"><sub>The picture shows the Chinese version of the sentence for another tool; use the sentence above</sub></p>

**You'll see**: Claude replies with a `https://claude.ai/artifact/…` URL. Note it down for step 5. Only you can see the page.

### Step 4: Create the tasks

**Option A: ask Claude** (easiest). Send this in a conversation (replace `<folder>` with the location from step 1):

```text
Create a scheduled task from <folder>/skills/tidy-session-titles/locales/en/SKILL.md that runs at 9 pm every Monday and Thursday, named "Tidy session titles".
```

```text
Create a scheduled task from <folder>/skills/apply-session-review/locales/en/SKILL.md that runs run manually, named "Apply session review (run manually)".
```

**Option B: do it yourself**. Click **Scheduled tasks** (排程任務) in the left sidebar:

<p align="center"><img src="docs/images/steps/01-scheduled-nav.png" width="260" alt="The menu at the top of the left sidebar, with Scheduled tasks boxed in red"></p>

Then click **New task** (新增任務) at the top right, give it a name, paste in the whole `SKILL.md`, and choose how often it runs:

<p align="center"><img src="docs/images/steps/03-scheduled-list.png" width="640" alt="The Scheduled tasks page, with the New task button boxed in red"></p>

**You'll see**: both tasks on the Scheduled tasks page.

### Step 5: First run

Under **Scheduled tasks**, open "Tidy session titles" and click **Run now** (立即執行) at the top right:

<p align="center"><img src="docs/images/steps/04-run-now.png" width="640" alt="A task page's title bar, with Run now boxed in red"></p>
<p align="center"><sub>The picture shows a different task; the button is in the same place</sub></p>

On the first run it asks for the full path to the rules file and the review page URL. Answer each one; it writes your answers back into the task and won't ask again.

**You'll see**: Claude reports the results, and the page from step 3 shows them.

---

## 4. Settings

### UI language

| Part | How to choose |
| --- | --- |
| Tasks | For English, create the tasks from `skills/<task>/locales/en/SKILL.md`; the default `SKILL.md` is Traditional Chinese |
| Rules file | Start from `rules/rules.en.md` |
| Review page | Switch with “中 / EN” at the top right (remembered); set `CONFIG.language` to `zh-Hant` or `en` to fix it, or leave the default `auto` to follow the browser |

### Other settings

| Setting | Where | Meaning | Example |
| --- | --- | --- | --- |
| Rules file | The tasks' “Settings” table | Full path to the rules file on your computer | `~/Documents/claude-session-tidy/rules/rules.en.md` |
| Review page | The tasks' “Settings” table | The URL from step 3 | `https://claude.ai/artifact/…` |
| `CONFIG.groups` | Top of the page | Groups you can pick when fixing; must match the rules file exactly | `["Work","Learning"]` |
| `CONFIG.applyTaskName` | Top of the page | The apply task's name, which the page tells you to press | `Apply session review (run manually)` |

The tasks ask for their two settings on the first run, so you don't need to edit them by hand.

---

## 5. How it works

**Regular tidy-up**: following the rules file, the tidy-up task:

- sorts each conversation into a group (judging by its folder and content), creating a group only when needed;
- renames it to the `tag｜content ▲` format, with ▲ on unfinished ones;
- writes a one-sentence summary and keeps the latest question and answer;
- **leaves alone** anything that fits no group or that it can't tell is finished, marking it “Needs your decision”.

**Review on the page**: open the review page's “To review” tab:

| Button | What it does |
| --- | --- |
| Confirm | This one is right; it won't be changed again |
| Fix | Write the right group, title or a note |
| Delete | Take it out of the sidebar (**archived** on the next run, never deleted permanently; you can restore it until then) |
| Latest Q&A | See your last question and Claude's answer without opening the conversation |

**Apply right away**: if you don't want to wait for the next run, press “Apply changes” on the page, then “Run now” on the apply task under “Scheduled”. It's done in about a minute.

---

## 6. Scope: what's not included

| | Contents |
|---|---|
| ✅ **Included** | The full prompts for both tasks (Chinese and English), rules templates (Chinese and English), the review page (Chinese and English) |
| ❌ **Not included** | Anyone's conversations, titles or results (they live in your own claude.ai page database), the author's own group rules |

The image in this README is an illustration with **example data**.

---

## 7. Remove or modify

- **Turn off**: under “Scheduled”, turn off or delete both tasks; delete the review page on claude.ai if you like.
- **Change the rules**: edit the rules file and the next run follows it. Or reply to the tidy-up report with something like “add a tag …” and Claude updates the rules file for you.
- **Change the page's text**: it's all in `STRINGS` in `web/session-review.html`, Chinese and English side by side. Then ask Claude to publish it to the same URL.

---

## 8. FAQ

<details>
<summary>Will it delete my conversations by mistake?</summary>

No. The tasks only **archive** conversations you pressed “Delete” on, or that you clearly agreed to in a conversation, and never delete permanently. Archived conversations can be brought back in the app.

</details>

<details>
<summary>What if a task puts a conversation in the wrong group?</summary>

Press “Fix” on the page and write the right group or title. The next tidy-up (or the apply task) changes it as you wrote, and leaves it alone after that.

</details>

<details>
<summary>Can I use it without the review page?</summary>

Yes. Tell the task on the first run that you have no page, and it reports the results in the conversation only.

</details>

---

## 9. Maintenance and issues

These are tools the author uses every day, **not a full-time maintained product**:

- **Updates**: synced here from time to time after the author changes their own copy, and listed in the [Changelog](#11-changelog) at the bottom.
- **Issues**: read, but replies may be slow. Reports with your Claude version and the task's report get looked at first.
- **Translations**: if the English reads oddly, or you'd like another language, PRs are welcome.

---

## 10. License

| Part | License | In short |
| --- | --- | --- |
| **Everything** | [MIT](./LICENSE) | Use, modify and sell freely; keep the LICENSE file |

---

## 11. Changelog

### 2026-11-28

**Docs**
- Added “Why you need this”, an architecture diagram, and a picture for every install step (real app screenshots).

### 2026-11-22

- First release: the tidy-up task, the apply task, rules templates and the review page, all in Traditional Chinese and English.
