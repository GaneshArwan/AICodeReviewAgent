# AI Code Review Agent

Reviews GitHub pull requests with a LangGraph.js workflow and the LLM provider of your choice.

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Live demo

Live deployment: [ai-code-review-agent-sigma.vercel.app](https://ai-code-review-agent-sigma.vercel.app/)

![Walkthrough of the dashboard and the LLM provider selector](docs/media/demo.gif)

[Watch the MP4 walkthrough](docs/media/demo.mp4)

## Screenshots

| Dashboard | LLM provider selector |
| :---: | :---: |
| ![Dashboard with the repository scan form](docs/media/screenshot-desktop.png) | ![Provider dropdown listing OpenAI, Anthropic, Google Gemini, and Local API](docs/media/screenshot-interactive.png) |

## Why this exists

Manual code review takes time and misses subtle security problems once a diff gets large. This agent runs the first review pass. It splits large pull requests into chunks, audits them for security issues, and returns inline feedback, so human reviewers can spend their time on architecture instead of typos and common security flaws.

## Quick start

```bash
git clone https://github.com/GaneshArwan/AICodeReviewAgent.git
cd AICodeReviewAgent
npm install
cp .env.example .env
```

Open `.env` and fill in your GitHub OAuth and LLM provider credentials, then start the dev server:

```bash
npm run dev
```

The dashboard runs at [http://localhost:3000](http://localhost:3000).

## Prerequisites

- Node.js 20.9 or later (required by Next.js 16)
- npm 9 or later
- A [GitHub OAuth application](https://github.com/settings/developers) for authentication
- An OpenAI API key, or a key for another provider supported by LangChain

## Configuration

Authentication and pull request access need a GitHub OAuth app:

1. Go to **GitHub Settings** -> **Developer settings** -> **OAuth Apps** -> **New OAuth App**.
2. Set the **Homepage URL** to `http://localhost:3000`.
3. Set the **Authorization callback URL** to `http://localhost:3000/api/auth/callback/github`.
4. Copy the **Client ID** and **Client Secret** into `.env`.

| Variable | Description |
| :--- | :--- |
| `GITHUB_ID` | GitHub OAuth app client ID |
| `GITHUB_SECRET` | GitHub OAuth app client secret |
| `NEXTAUTH_URL` | Canonical URL of the site, for example `http://localhost:3000` |
| `NEXTAUTH_SECRET` | Random string used to hash tokens and sign cookies |

## Architecture

LangGraph.js runs the review as four nodes that pass structured state to each other:

```mermaid
graph TD
    A[Start: PR Review Request] --> B[Node 1: fetch_pr]
    B --> C[Analyze State: Check Diff Size]
    C -- "Diff > 5,000 lines" --> D[Split into Batches]
    C -- "Diff <= 5,000 lines" --> E[Node 2: analyze_chunks]
    D --> E
    E --> F[Node 3: security_check]
    F --> G[Node 4: synthesize]
    G --> H[End: Output Final Review]
```

1. `fetch_pr` retrieves pull request metadata and the raw diff from the GitHub REST API.
2. `analyze_chunks` splits large diffs into file chunks and processes them in parallel to stay within context limits.
3. `security_check` runs a separate pass for security problems such as hardcoded secrets and injection flaws.
4. `synthesize` merges all findings, resolves conflicting recommendations, and returns a verdict: `Approve`, `Request Changes`, or `Comment`.

## License

MIT License
