# Scenario 7 — Shareable Balloon Message with GitHub Copilot App and Wayfinder SDD

Turn a playful idea into a reviewed implementation by moving from questions, to specification, to a GitHub Issue, to code.

**Time:** ~75 minutes  
**Tooling:** GitHub Copilot App + GitHub Issues + Matt Pocock skills + Playwright

## Prereqs

See [docs/prerequisites.md](prerequisites.md). Key requirements:

- GitHub Issues are recommended for this scenario. Matt Pocock's skills can also use local files or GitLab, but those variants are not covered by the workshop steps.
- A GitHub repository with Issues enabled.
- The [GitHub Copilot App](prerequisites.md#github-copilot-app-setup), Git, and a GitHub account with a Copilot plan or your own model provider.
- GitHub CLI installed and authenticated (`gh auth status`) to create a repository.
- Node.js 22.20+ for the skills installer.
- Playwright through the App's [MCP configuration](prerequisites.md#playwright-mcp-configuration) or the CLI backup.

## Step 1 — Prepare the scenario repository

All app, specification, and test files are generated during this scenario.

From any parent directory you choose, create and publish an empty repository. This example creates a **public** repository; replace `--public` with `--private` or `--internal` if needed.

```bash
mkdir balloon-message
cd balloon-message
git init -b main
git commit --allow-empty -m "Initialize Balloon project"
gh repo create balloon-message --public --source=. --remote=origin --push
git switch -c balloon-workshop
```

Enable GitHub Issues if they are not already available. You can choose another folder and repository name, or use a feature branch in an existing GitHub repository with Issues enabled.

Use a terminal in this project folder for the remaining setup commands.

## Step 2 — Install and configure Matt Pocock's skills

From the project folder, install the process skills for GitHub Copilot:

```bash
npx skills@latest add mattpocock/skills --agent github-copilot
```

In the installer, include `setup-matt-pocock-skills`, `wayfinder`, `to-spec`, `to-tickets`, `implement`, `code-review`, `research`, `prototype`, `grilling`, `domain-modeling`, and `tdd`.

Open the **GitHub Copilot App** after installing the skills:

1. Next to **Sessions**, select **+** and choose **Open local folder**.
2. Select the `balloon-message` folder you just created, or your existing project folder.
3. Start a session on **This computer** using **Current checkout** so the project-installed skills are available.

In the App session, run:

```text
/setup-matt-pocock-skills
```

Choose **GitHub Issues** as the issue tracker for this workshop. The setup also supports local files and GitLab for other workflows. Keep generated documentation at the project root.

## Step 3 — Chart the work with Wayfinder

Send:

```text
/wayfinder

I want to build a playful web app where a Sender creates and previews a Balloon
with a short Message for a Recipient, then shares an unguessable link. The
Recipient opens the link without an account and reveals the Message through an
animated balloon experience.
```

Wayfinder creates a `wayfinder:map` issue and child decision tickets.

## Step 4 — Resolve every Wayfinder issue

In the GitHub Copilot App, type `#` to search for and select each child issue created by the map, then run:

```text
/wayfinder #<selected-issue>
```

Depending on the ticket, Wayfinder may guide a research task, a grilling conversation, or a prototype. Repeat this for every issue until all decision tickets are resolved and the map's route is clear.

Keep these decisions:

- Canonical terms are **Balloon**, **Sender**, **Recipient**, **Message**, and **Share Link**.
- Sender name, Recipient name, Message, color, creation time, and expiry time are stored.
- Message is required and limited to 280 characters.
- Share Links use cryptographically random URL-safe identifiers, never sequential IDs.
- A Share Link is reusable for seven days, then expires. It cannot be edited or revoked in version 1.
- Use Node.js, Express, and SQLite with a vanilla browser UI; add API and Playwright end-to-end tests.
- Support keyboard users, screen readers, and reduced motion.
- No accounts, moderation, filtering, rate limiting, analytics, delivery integrations, or production hosting.
- `CONTEXT.md` contains the glossary.
- ADR-0001 records the seven-day reusable-link decision.

## Step 5 — Convert the map into a specification

Select the resolved Wayfinder map with `#` in the App, then run:

```text
/to-spec #<wayfinder-map-issue>
```

Review the generated specification, `CONTEXT.md`, and ADR-0001 before continuing.

## Step 6 — Create the implementation GitHub Issues

Send:

```text
/to-tickets
```

Review and approve the proposed implementation issues and their blocking dependencies. Verify that another developer could implement each issue without the chat history.

## Step 7 — Implement the issues with Fleet

In the App session, use Fleet to implement the currently unblocked issues in parallel. Type `#` and select each ready issue:

```text
/fleet /implement #<ready-issue-1> #<ready-issue-2>
```

Fleet distributes the issues across agents; each `/implement` run reads its issue and linked specification, validates the work, and invokes `/code-review` automatically. Repeat with newly unblocked issues until all are complete.

Expected generated structure:

```text
balloon-message/
├── CONTEXT.md
├── docs/adr/0001-seven-day-share-links.md
├── package.json
├── src/
├── public/
├── data/
├── tests/api/
└── tests/e2e/
```

The exact internal module layout may differ. The API, UX, accessibility, and lifecycle contracts must not. Review the automatic code-review findings and confirm blocking issues were fixed.

## Step 8 — Create and merge the pull request

After Fleet finishes, create one pull request for the completed Balloon implementation. Link the generated specification and connect the complete issue chain in the pull request body with closing references:

```text
Closes #<wayfinder-map-issue>
Closes #<wayfinder-child-issue-1>
Closes #<wayfinder-child-issue-2>
Closes #<implementation-issue-1>
Closes #<implementation-issue-2>
```

Add a `Closes` line for every map, decision, specification, and implementation issue created during the scenario. GitHub links them to the pull request and closes any still-open issues when the pull request merges.

Review the pull request, wait for checks and the automatic code review to pass, then merge it.

## Step 9 — Run and validate

The completed implementation tells you exactly how to run the application and its tests. Follow those generated instructions rather than assuming specific commands or script names.

Manual checklist:

1. Create a Balloon with Sender, Recipient, Message, and a chosen color.
2. Confirm preview matches the created Balloon.
3. Copy the Share Link and open it in a private browser window.
4. Reveal the Message with mouse, Enter, and Space.
5. Reload and reopen the same link; confirm it remains available.
6. Submit missing fields and a 281-character Message; confirm inline friendly errors.
7. Open unknown and expired links; confirm branded explanations without technical details.
8. Enable reduced motion; confirm the Message is available without celebratory movement.
9. Navigate the complete Sender and Recipient flows using only the keyboard.

## Troubleshooting

- Copilot cannot access the repository → confirm the App is authorized for the repository.
- `/wayfinder` or another process skill is missing → rerun `npx skills@latest add mattpocock/skills --agent github-copilot`, include `setup-matt-pocock-skills` and the required workflow skills, then start a new App session in the same checkout.
- Issue creation fails → enable GitHub Issues and confirm write permission.
- `npm` or Node is missing → install Node.js 22.20+.
- Playwright browser is missing → run `npx playwright install chromium`.
- SQLite native package fails to install → use the Node version required by the generated `package.json`, reinstall dependencies, and rerun the API tests.

## What you learned

- Wayfinder turns uncertainty into a shared map of decision issues.
- A specification becomes a self-contained GitHub Issue.
- The implementation session works from repository artifacts instead of hidden chat context.
- Code review checks both engineering standards and the originating specification.
