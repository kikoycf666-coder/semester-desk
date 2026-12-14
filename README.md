<p align="right">
  <a href="README.md"><img src="assets/language-en-active.svg" alt="English" height="28"></a>
  <a href="README.zh-CN.md"><img src="assets/language-zh.svg" alt="简体中文" height="28"></a>
</p>

# Semester Desk

A one-page dashboard for college students that pulls every deadline, quiz and exam from your course sites into one place — and keeps a notes-style to-do list next to it.

Built as a [Claude](https://claude.ai) artifact: the page runs inside Claude, reads your Gmail / Notion through Claude's connectors, and a Claude scheduled task syncs your course sites once a day.

![Semester Desk with sample data](docs/screenshot.png)

## Features

- **All deadlines in one list**: Brightspace, Gradescope, PrairieLearn, plus quiz/exam dates from your syllabi. Duplicates across sources are merged.
- **14-day strip**: one colored bar per item (exam / quiz / HW / project / lab), so busy days stand out.
- **Status at a glance**: submitted / graded (with score) / not submitted, a countdown, and a red or orange bar when something is due within 3 or 7 days.
- **Per-item study to-dos**, with optional suggestions that only come from material that actually exists on your course sites.
- **To-do panel**: a free-form *List* and a *Today* column. Drag lines (or ⌘-click several) into Today, tick them off, and finished items fold into a dated "已完成 / Done" history.
- **Unread mail** (collapsed) from Gmail.
- **Sync**: a daily scheduled task, plus a *Sync now* button. Submission receipts in Gmail are used as a backup when a site doesn't show your submission.

## How it works

```
course sites ──(your signed-in browser, read-only scripts)──► Claude scheduled task ──► artifact database
Gmail / Notion ──(Claude connectors, read-only)───────────────────────────────────────► the page
```

- `index.html` — the page. It reads the artifact database (`sources/*`, `desk/memo`, `todos/*`) and calls the Gmail and Notion connectors.
- `sync/*.js` — scripts the scheduled task runs inside each course site, using the session you are already signed in with. They only read.
- `sync/sync-task-prompt.md` — the prompt for the scheduled task.

## Setup

You need a Claude plan with artifacts, connectors and scheduled tasks, and the Claude desktop app (the sync uses Claude's built-in browser on your computer).

1. **Edit `CONFIG`** at the top of the `<script>` in `index.html`: term name, first Monday of the term, your course codes (up to 4 get colors), optionally a Notion page id.
2. **Publish the page** — ask Claude: *"Publish index.html as an artifact with these capabilities"*:
   ```json
   {
     "db":  { "rules": [{ "path": "", "write": "admin" }] },
     "mcp": { "servers": [
       { "server": "Gmail",              "tools": ["search_threads"] },
       { "server": "Notion",             "tools": ["notion-fetch"] },
       { "server": "Claude Code Remote", "tools": ["fire_trigger"] }
     ] }
   }
   ```
   Drop the Notion entry if you don't use it. Connect Gmail (and Notion) in Claude's connector settings.
3. **Sign in to your course sites** once in Claude's built-in browser (in the desktop app). The sync never types passwords; if a site is signed out it reports "sign-in needed".
4. **Create the scheduled task** from `sync/sync-task-prompt.md` (fill in your artifact link and school URLs, paste the scripts), set it to run daily on your computer, and put its id (`trig_…`) into `CONFIG.syncTaskId` so *Sync now* works. Republish the page.
5. Open the page in Claude. Until the first sync it shows clearly labeled sample data.

### Adapting to your school

- Brightspace: change the URL, and `COURSE_RE` in `sync/brightspace.js` if your course codes look different.
- PrairieLearn: the course-code regex at the top of the loop assumes CS courses; adjust as needed.
- Other systems (Canvas, Moodle…): write a script that returns `{courses, items}` with items shaped like
  `{source, course, name, due (ISO), kind: "assignment"|"quiz"|"exam", status, note, url}` and add it to the prompt.
- Notion (optional): the parser reads tables under `## COURSE-CODE …` headings whose cells contain dates like `10/14`.

## Notes and responsible use

- **Personal, read-only use.** The scripts read pages you can already see when signed in; they don't submit, change or download anything, and never handle your password. Check your school's IT policy and each platform's terms before automating access to them.
- **Your data stays in your account.** Synced items and to-dos live in your artifact's private database. Don't commit exports of it (the `.gitignore` excludes `*.json`).
- Dates and statuses are only as accurate as the source pages and the last sync — always double-check the original site before a deadline.
- Not affiliated with Anthropic, D2L/Brightspace, Gradescope (Turnitin) or PrairieLearn.

## License

MIT — see [LICENSE](LICENSE).
