# Artisan Workbench

Personal production apps by **Rob Davies** ([rdLHU](https://github.com/rdLHU)), a solo builder. This repository is a short portfolio of work that otherwise lives in private repos: a write-up, an architecture diagram, and screenshots.

I design, build, test, and run the **Artisan Workbench** — a private suite of web apps on Cloudflare, protected by Cloudflare Access. The featured example is a chronological Bible study app I use daily. The same platform also hosts a Journal app and a household finance app (MiniMint). I build everything with Grok Bot: a small team of Grok Bots works as my engineering and operations crew, with git and GitHub as the source of truth.

## The Bible app

A chronological reading app for the desktop, plus a phone web app (PWA). Among the features in daily use:

- Chronological readings, with a static Bible timeline
- Original-language word study (Hebrew and Greek) beside the verse, using [STEPBible-Data](https://github.com/STEPBible/STEPBible-Data) (CC BY 4.0; credit [STEP Bible](https://www.stepbible.org/) and Tyndale House, Cambridge)
- Search, including **meaning search**: type a verse the way you remember it, and the closest Majority Standard Bible verses come back. The index is public MSB text, embedded with Workers AI (`@cf/baai/bge-base-en-v1.5`) and stored in Vectorize, with a short rerank (`@cf/baai/bge-reranker-base`)
- A quotes library with the same kind of meaning search

Personal readings and notes stay in D1 behind Access. This repo shares screenshots only — no study text, journal entries, or other personal data.

## Stack

As actually used in the Workbench:

- **Cloudflare Pages** and **Pages Functions** for the site and API (JavaScript front ends, Python build)
- **D1** for application data
- **Workers AI** and **Vectorize** for meaning search
- **Workers**, **Queues**, and **Workflows** for scheduled jobs, write processing, and backups
- **R2** for private backup storage
- Automated tests, including Playwright browser runs, before a change is released

Preview and production use separate databases and queues so development never writes live personal data.

## A team of Grok Bots

The bots are coworkers with distinct jobs, not one long chat:

| Bot | Role |
|---|---|
| **RayBot** | Chief: routes work, plans, checks, and handles one-offs |
| **Artisan** | Engineer: builds and maintains the Workbench and its apps |
| **Selah** | Bible specialist: study and the content side of the Bible and Journal apps |
| **Runner** | Routines only — scheduled jobs, no chat |

Team documents are **docs-as-code** in a private GitHub repo: short SOPs, shared rules, and living notes. Changes go through pull requests; bots never push to `main`. Each PR gets a fresh-session review plus the repo's automated rough-cut checks (GitHub Actions). Hard limits are enforced in code. Repeatable processes are saved as skills. SOPs stay short and cover roles and judgment.

Guardrails I actually use: one source of truth; ask before anything irreversible; never invent facts; protect live data (build and test on made-up data); and push back or simplify before adding complexity.

```mermaid
flowchart LR
  subgraph People[People and bots]
    Rob[Rob]
    RayBot[RayBot — chief]
    Artisan[Artisan — engineer]
    Selah[Selah — specialist]
    Runner[Runner — routines]
  end

  subgraph CF[Artisan Workbench on Cloudflare]
    Access[Cloudflare Access]
    Pages[Pages + Functions]
    D1[(D1)]
    AI[Workers AI]
    VZ[Vectorize]
    Workers[Workers + Queues + Workflows]
    R2[(R2 backups)]
  end

  GitHub[Private GitHub: app and docs-as-code]

  Rob --> RayBot
  RayBot --> Artisan
  RayBot --> Selah
  RayBot --> Runner
  Artisan --> GitHub
  Artisan --> Pages
  Rob --> Access --> Pages
  Pages --> D1
  Pages --> AI
  Pages --> VZ
  Pages --> Workers
  Workers --> D1
  Workers --> R2
```

## Screenshots

Clean UI only, with no personal notes or journal text.

1. Chronological reading plan: each book with author, date, audience and summary
   ![Chronological references](screenshots/01-chronological.png)

2. AI search by meaning: type a verse the way you remember it ("enter my rest" finds Hebrews 4)
   ![AI meaning search](screenshots/02-ai-search.png)

3. Library of public-domain Christian books with reading progress
   ![Books library](screenshots/03-books.png)

4. Zoomable Bible timeline (dark mode)
   ![Bible timeline](screenshots/04-timeline-dark.png)

5. Chapter grid with a side reader and translation switcher
   ![Chapter reader](screenshots/05-reader.png)
