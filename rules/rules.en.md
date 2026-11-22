# Title and group rules

This is the single source of rules for conversation titles and sidebar groups. The weekly tidy-up task and the “apply review” task both follow it. When the rules change, change them here only.

> The groups and tags below are **examples**; replace them with your own. Then update `CONFIG.groups` in the review page to match (see “Settings” in the README).

Last updated: {{YYYY-MM-DD}}

---

## 1. Sidebar groups

Decide which group a conversation belongs to first, then title it. Group names have no icons or prefixes.

| Group | What goes in it | Usually opened in folder |
|---|---|---|
| Work | Projects and documents for your job | work |
| Tools | Claude mods, settings, small tools | any |
| Quick questions | Small questions, such as computer tips or Claude features | any |
| Learning | Courses, reading, practice | any |

- Create a group only when a conversation needs to go in it; never create empty groups.
- If a conversation fits no group, leave it ungrouped and ask the user. Never invent a new group.

## 2. Conversation titles

**Format: `tag｜content ▲`**

- **tag**: the topic, first, in lowercase English or a short name.
- **｜**: a full-width vertical bar with no spaces around it.
- **content**: only what the tag doesn't already say. If the tag is claude, don't write “Claude tool” in the content.
- **▲**: a solid triangle meaning “not finished yet”, with a space before it. Remove it when done.

### Current tags

| Tag | Used for | Example |
|---|---|---|
| claude | Tool-building conversations; questions about Claude features | `claude｜token usage display` |
| mac | Mac how-to questions | `mac｜turn off the Quick Note hot corner` |

Other groups don't have tags yet; ask the user when one comes up.

### How to tell a conversation is finished

- The user says it's done, the problem is solved, or the conversation reached a conclusion → remove ▲.
- If you can't tell, list it for the user to confirm. Don't guess.
