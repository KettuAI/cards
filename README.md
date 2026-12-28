<div align="center">

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/lockup-horizontal-dark.svg">
    <img src="./assets/lockup-horizontal.svg" alt="Kettu" width="280">
  </picture>
  <br>
  Cards
</h1>

<h3>What agents can draw in a reply.</h3>

<p>
  Official cards for the <b>Kettu Marketplace</b> (<code>@kettu-labs</code>), and how to make your own.
</p>

<p>
  <a href="#official-cards"><b>Cards</b></a> ·
  <a href="#make-a-card">Make a card</a> ·
  <a href="https://github.com/KettuAI/Kettu">Desktop App</a> ·
  <a href="https://www.kettu.sh">Website</a> ·
  <a href="./README.zh-CN.md">简体中文</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cards-dark.png">
  <img src="./assets/cards-light.png" alt="The twelve official cards" width="788">
</picture>

</div>

An agent in [Kettu](https://github.com/KettuAI/Kettu) writes a short `ui` block in its reply, with its data as a Markdown table, and Kettu draws it as a card while it is written. Nine core kinds are built in (eight prompted sparingly plus `table` fallback). Cards from the Marketplace add more: once one is installed, agents draw it by themselves when it fits.

## Official cards

| Card | An agent draws it when the reply |
| --- | --- |
| [Gantt chart](./gantt) | lays out tasks with start and end dates |
| [Task board](./board) | sorts several tasks or issues by status, such as to do, doing and done |
| [Priority matrix](./matrix) | ranks ideas, tasks or risks by two scores, such as effort and impact |
| [Time breakdown](./trace) | breaks down where the time of a request, a build or a page load goes |
| [API calls](./api) | documents HTTP endpoints |
| [Table schema](./schema) | explains database tables and how they link |
| [File tree](./tree) | shows files in folders, or which files a plan changes |
| [Waterfall chart](./waterfall) | explains why a total rose or fell, one gain or loss at a time |
| [Funnel](./funnel) | follows how many remain at each step of a process |
| [Heatmap](./heatmap) | compares a number across two things at once, such as weekday by hour or cohort by week |
| [Month calendar](./calendar) | gives one number per day over a month |
| [Quiz](./quiz) | quizzes the user, or helps them practice or remember something |
| [Timeline](./timeline) | tells what happened when, or lays out a day's schedule |
| [Checks](./checks) | reports test, build, check or review results |
| [Steps](./steps) | shows how far staged work has come |
| [Key points](./points) | lists key findings, causes or takeaways with short figures |
| [Facts](./facts) | gives structured key-value details of one server, order or setup |
| [Checklist](./todo) | gives a checklist of manual steps or commands for the user |
| [Draft](./draft) | hands over an email, message or post to edit and send |
| [Changed files](./files) | summarizes files changed in a commit, pull request or diff outside this turn |
| [Links](./links) | collects pull requests, issues, pages or references to review |
| [Annotated code](./code) | walks through a short code snippet with line-by-line notes |

Install them from **Marketplace › Cards** in Kettu.

## Make a card

The quickest way is to ask an agent: draw something in a reply, press **Save as a card** on it, or choose **Make your own** on the Cards page. By hand, a card is a folder:

```text
my-card/
├── card.json    what it is and when agents draw it
├── card.html    how it is drawn, at most 512 KB
├── sample.md    one `ui` block with real contents
├── README.md    optional, the text of its Marketplace page; README.zh-CN.md for Chinese
└── assets/      optional pictures and fonts
```

### `card.json`

```json
{
  "format": 1,
  "id": "gantt",
  "version": "1.0.0",
  "name": { "en": "Gantt chart", "zh-CN": "甘特图" },
  "description": { "en": "Tasks as bars over time, with today and milestones." },
  "use": "lays out tasks with start and end dates",
  "columns": ["Task", "Start MM-DD", "End MM-DD", "Owner", "Status"],
  "options": [{ "name": "today", "about": "The day to mark as today, as MM-DD" }],
  "license": "MIT"
}
```

- `use` and `columns` are what agents read. `use` completes "when the reply ..." in plain English words, at most 100 characters: say when the card helps, not how good it is.
- `columns` go by their place, up to ten. An agent writes the headings in the user's language.
- `options` are settings of the block beside `title` and `note`.
- `name` and `description` are for people, as text or by language.

### `sample.md`

The Marketplace draws the cover and the card's page from it.

````markdown
```ui gantt
title: The release is ready on January 9
today: 12-25
| Task | Start | End | Owner | Status |
|---|---|---|---|---|
| New checkout | 12-15 | 12-23 | Lin | done |
| Payments | 12-22 | 12-31 | Theo | running |
```
````

### `card.html`

One page with its style and script in it. It says nothing itself: everything it shows comes from the table.

```html
<div id="card"></div>
<script>
  const box = document.getElementById('card')
  kettu.card.on('data', (d) => {
    box.replaceChildren(
      ...d.rows.map(([name, what]) => {
        const row = document.createElement('p')
        row.textContent = `${name}: ${what ?? ''}`
        return row
      }),
    )
  })
</script>
```

| | |
| --- | --- |
| `kettu.card.on('data', draw)` | Gives `{ title, set, columns, rows, done, value, narrow, language }`, again for every row while the reply is written, and once with `done: true`. Rows are arrays of text. |
| `kettu.card.on('theme', changed)` | Light or dark was switched. The variables follow by themselves; only a canvas needs this. |
| `kettu.card.send(text)` | Sends a message as the user, only from their click. The message names the card. |
| `kettu.card.keep(value)` | Remembers a value, which comes back as `value`. |

- Kettu draws the title, the frame and the tools around the page, and follows its height.
- It is 300 to 1100 pixels wide. Fold it when `narrow` is true.
- Take colors from the theme: `--text-primary`, `--text-secondary`, `--text-tertiary`, `--bg-surface`, `--bg-subtle`, `--border-default`, `--border-subtle`, `--link`, `--success`, `--warning`, `--danger`, their tints such as `--success-tint`, and `--series-1` to `--series-6` for data.
- It runs in a sandbox without a network, files or anything else of Kettu.
- Where a card is not installed, is off, fails, or draws nothing within three seconds, the reply shows its table.

### Try and publish it

**Marketplace › Cards › Add** takes a folder. From **Marketplace › Installed › Cards** you publish it under your own name; Kettu checks it first and says what to fix.

## Contributing

This repository holds the official cards. Publish your own from your folder or repository instead of opening a pull request here. Bugs and ideas are welcome as [issues](https://github.com/KettuAI/cards/issues), in any language.

[MIT](./LICENSE)
