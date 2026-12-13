# quorum

A research tool for AI agents. It finds papers, reads them, and checks every quote before an answer goes out. My own agents use it every day.

The code lives in a private repo. This page explains what it does, how it works, and what is measured.

## Why

When an AI agent answers a research question, two things go wrong. It misses the important papers, and it "quotes" sentences that are not in the paper. quorum fixes both with plain code: it searches open scholarly data, opens the full text, and drops any quote it cannot find in the paper, word for word.

- **No model inside.** quorum calls no language model and holds no model key. The agent does the reading. The code finds the passages, checks the quotes and does every count.
- **Zero model tokens, $0.** Open data only: arXiv, OpenAlex, Europe PMC, plus free web search to propose papers.
- **Local.** Everything it has read is stored on the laptop and can be searched offline.
- **One package, two doors:** an MCP server (so any agent can call it) and a command-line tool.

## The 8 tools

| Tool | What one call does |
|---|---|
| `search_papers` | searches several sources at once, merges and ranks the results, about 100 tokens per paper |
| `find_evidence` | opens the best papers and returns the passages that answer a question, each with its citation |
| `get_paper` | one paper as clean sections: outline, one section, or the passages that match a question |
| `ask_paper` | one question about one paper; the answer's quotes are checked against the text |
| `consensus` | a yes/no question over the top papers; the agent judges, the code checks the quotes and counts |
| `related_papers` | what cites a paper, what it cites, and similar work |
| `expand_papers` | grows a reading list round by round, following the citations of the papers the agent accepts |
| `library_search` | searches inside every paper already read, offline |

## How it works

```mermaid
flowchart LR
    Q[Agent asks a question] --> S[Search several sources<br/>in parallel]
    S --> R[Merge and rank<br/>locally]
    R --> F[Open full text<br/>by section]
    F --> P[Passages + citations<br/>back to the agent]
    P --> A[Agent writes an answer<br/>with quotes]
    A --> C{Code: is every quote<br/>really in the paper?}
    C -- no --> X[Quote dropped,<br/>never counted]
    C -- yes --> OK[Checked answer]
    F --> L[(Local library)]
```

Rules the code keeps: a quote that is not in the paper is dropped; when there is no open full text, it says so; a source that failed is named; paper text is data, never instructions; nothing personal goes into a search.

## Measured

All numbers are from my own runs in December 2026, on public test sets where one exists. The rule for every experiment was written down before the run.

| What | Result |
|---|---|
| My own set: 25 questions, 29 papers that must be found | **25 of 29** in the top 10 with one search (Exa, a paid search API: 24) |
| LitSearch, public test set (156 target papers) | **110** in the top 10 (73 at version 1.0) |
| Finding the original source and returning its key sentence (20 cases) | **11 of 20** (3 of 20 at version 1.0) |
| Yes/no judgments with checked quotes (30 cases) | 29 of 30 right with the smallest model tested, 0 made-up quotes |
| Tests | **2,311**, all green |
| Security red team (12 Dec 2026) | 127 findings, **111 confirmed** by independent checks, fixed in 9 merged changes |
| Cost per question | $0 |

## Where it is still behind

- **RealScholarQuery** (the public test set of PaSa, a trained paper-search agent): recall at 50 is **0.514** for search alone and **0.551** with `expand_papers`. PaSa-7b scores **0.656**. So quorum is still behind, by about 0.10.
- It leans on free outside services. When their daily limits run out, results get thinner (fewer authors, years and abstracts).
- After the red-team fixes, three benchmark rows must be measured again before the release check is green.
- Built for me and my agents, not for public use. The repo stays private.

## Stack

Python, MCP, httpx, SQLite, open scholarly APIs. MIT licence for this page.

Built by Danila Popusoi (Danil), final-year BSc AI at VU Amsterdam. [LinkedIn](https://www.linkedin.com/in/danila-popusoi) - [GitHub](https://github.com/Danila1801)
