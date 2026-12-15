# TJH partner fit evaluator

A lightweight tool for The Job Hackers partnerships team. Add a prospective partner, answer guided questions, and get a fit score, a verdict, when to reach out, and talking points for your next meeting.

## The rubric

Partners are scored 1–5 on five dimensions, weighted into a fit score out of 100:

1. **Gaps filled.** Do they complement TJH rather than duplicate it? TJH covers job placement and career transition, skills training, practical experience, and networking.
2. **Reach and active community.** Total audience compared with active, engaged members.
3. **Potential and stage.** Maturity, stability and ambition.
4. **Diversity and demographics.** Geography, cultural representation and professional focus.
5. **Recency.** How warm the relationship is currently.

Scores are suggested from your answers, and you can override any of them. You can change the weights with the **Weights** button.

## What it gives you

- A fit score and verdict for each partner, with timing: reach out now, next quarter, or revisit in 6 months.
- Strengths, risks, questions to ask, collaboration ideas, and discovery call questions.
- A ranked list of partners, and a **Coverage** panel that shows which communities and regions your partners reach, and which they don't.
- A **Meeting view** with a short summary of every partner and a **Copy all** button.
- A **Copy research prompt** button that gives you a prompt for Claude or another AI tool. Paste the answer into **Paste AI results** to fill in the form.
- A light and dark mode switch.
- **Export backup** and **Import backup**, to keep a copy of your partner list and move it between versions of the tool.

## Two versions

| | Shared version on claude.ai | GitHub Pages version |
|---|---|---|
| Partner list | Shared with everyone you share the page with | Saved in your own browser only |
| One-click AI research from a website | Yes, if you're signed in to Claude | No |
| Paste AI results from any AI tool | Yes | Yes |
| Export and import backups | Yes | Yes |
| Everything else | Yes | Yes |

The shared list and the AI fill-in rely on claude.ai, so on GitHub Pages the tool saves partners in your browser instead and one-click research is off. Use the claude.ai version for team work. On the GitHub version, export a backup regularly, because clearing your browser data deletes the list.

## Files

| File | What it is |
|---|---|
| `index.html` | The tool: markup and script |
| `brand.css` | The Job Hackers house style, unchanged from the style guide |
| `app.css` | This tool's own styles, including dark mode |
| `assets/` | The TJH logo, in Lapis for light mode and white for dark mode |

No build step. Open `index.html` in a browser, or serve the folder with any static host.
