
# 🌍 Open Source Complete Guide

> How to **contribute** to open source, how to **maintain** a project so contributors come easily, and how to **use AI the right way**.
>
> Written in simple English, step by step, with diagrams.
> (Diagrams are written in **Mermaid**. They render automatically on GitHub, GitLab, VS Code with a Mermaid extension, and most Markdown viewers.)

---

## 📑 Table of Contents

1. [The Big Picture](#1-the-big-picture)
2. [Part A: Contributing to Someone Else&#39;s Project](#2-part-a-contributing-to-someone-elses-project)
3. [Part B: Maintaining Your Own Project (So Contributors Come)](#3-part-b-maintaining-your-own-project-so-contributors-come)
4. [Part C: Using AI the Proper Way](#4-part-c-using-ai-the-proper-way)
5. [Common Mistakes](#5-common-mistakes)
6. [30-Day Action Plan](#6-30-day-action-plan)
7. [Git Cheat Sheet](#7-git-cheat-sheet)
8. [Final Checklists](#8-final-checklists)

---

## 1. The Big Picture

Open source has **two roles**. You can be one or both.

| Role                  | What you do                                                            | Example                                        |
| --------------------- | ---------------------------------------------------------------------- | ---------------------------------------------- |
| **Contributor** | Help improve someone else's project (fix bug, write docs, add feature) | You fix a typo in React docs                   |
| **Maintainer**  | Own a project, review other people's work, make decisions              | You create `my-tool` and people send you PRs |

```mermaid
mindmap
  root((Open Source))
    Contributor
      Find a project
      Read the rules
      Pick an issue
      Make a small change
      Open a Pull Request
      Respond to feedback
    Maintainer
      Good README
      CONTRIBUTING guide
      Issue templates
      Good first issues
      Fast replies
      Automated tests
      Kind community
    Using AI
      AI is a helper not the author
      You must understand the code
      Test everything
      Follow project AI policy
      Be honest about AI use
```

### The Golden Rule

> **Open source is about people, not only code.**
> Be kind, be clear, be patient, be respectful of other people's time.

---

## 2. Part A: Contributing to Someone Else's Project

### 2.1 The Full Journey (Overview)

```mermaid
flowchart TD
    A([Start]) --> B[Choose a project you use or like]
    B --> C[Read README and CONTRIBUTING.md]
    C --> D[Look for good first issue label]
    D --> E{Is the issue free?}
    E -- No, someone is working --> D
    E -- Yes --> F[Comment: I would like to work on this]
    F --> G[Wait for maintainer to say OK]
    G --> H[Fork the repository]
    H --> I[Clone fork to your computer]
    I --> J[Create a new branch]
    J --> K[Make your changes]
    K --> L[Run tests and linter locally]
    L --> M{All pass?}
    M -- No --> K
    M -- Yes --> N[Commit with a clear message]
    N --> O[Push branch to your fork]
    O --> P[Open Pull Request]
    P --> Q[Maintainer reviews]
    Q --> R{Changes requested?}
    R -- Yes --> K
    R -- No --> S([Merged! 🎉])
```

---

### 2.2 Step-by-Step

#### STEP 1: Pick the right project

Do **not** start with a huge famous project (like Linux or Kubernetes). Start smaller.

**Good signs of a beginner-friendly project:**

- ✅ Has a clear `README.md`
- ✅ Has `CONTRIBUTING.md`
- ✅ Has labels like `good first issue`, `help wanted`
- ✅ Recent commits (active in the last 1 to 2 months)
- ✅ Maintainers reply to issues and PRs quickly
- ✅ Friendly tone in discussions

**Bad signs:**

- ❌ Last commit was 2 years ago
- ❌ Many open PRs with no replies
- ❌ No contribution guide
- ❌ Rude comments

**Best idea:** Contribute to a tool **you already use**. You understand the problem, so it is easier.

---

#### STEP 2: Read the rules BEFORE touching code

Read these files in this order:

```mermaid
flowchart LR
    A[README.md<br/>What is this project?] --> B[CONTRIBUTING.md<br/>How do I help?]
    B --> C[CODE_OF_CONDUCT.md<br/>How do I behave?]
    C --> D[LICENSE<br/>What can I do with the code?]
    D --> E[Open issues and PRs<br/>What is happening now?]
```

Things to find in `CONTRIBUTING.md`:

- How to set up the project locally
- Coding style rules
- Commit message format (some projects need `feat:`, `fix:` etc.)
- How to run tests
- Whether you must sign something (CLA or DCO)
- **Whether AI-generated code is allowed** (more in Part C)

---

#### STEP 3: Find an issue

1. Go to the repo → **Issues** tab
2. Filter by label: `good first issue`, `help wanted`, `documentation`, `beginner`
3. Pick one that you understand

**Types of contributions (not only code!):**

| Type                           | Difficulty | Notes                 |
| ------------------------------ | ---------- | --------------------- |
| Fix typo in docs               | ⭐         | Perfect first PR      |
| Improve README or examples     | ⭐         | Very valuable         |
| Add missing tests              | ⭐⭐       | Maintainers love this |
| Fix a small bug                | ⭐⭐       | Good learning         |
| Translate docs                 | ⭐⭐       | Helps global users    |
| Add a small feature            | ⭐⭐⭐     | Discuss first!        |
| Triage issues (reproduce bugs) | ⭐⭐       | Underrated help       |
| Review other PRs               | ⭐⭐⭐     | Builds trust          |

---

#### STEP 4: Tell the maintainer you want to work on it

Write a short comment on the issue:

```text
Hi! I would like to work on this issue.
My plan: update the function X to handle empty input and add a test.
Is that okay?
```

**Why?** It avoids two people doing the same work.
**Wait** for a reply (usually 1 to 7 days). Do not start a big change without agreement.

---

#### STEP 5: Fork, Clone, Branch

```mermaid
sequenceDiagram
    autonumber
    participant U as Upstream Repo<br/>(original project)
    participant F as Your Fork<br/>(on GitHub)
    participant L as Your Computer<br/>(local)

    U->>F: Click "Fork"
    F->>L: git clone
    L->>U: git remote add upstream
    Note over L: git checkout -b fix-issue-123
    L->>L: Edit code, run tests
    L->>L: git commit
    L->>F: git push origin fix-issue-123
    F->>U: Open Pull Request
    U-->>F: Review comments
    F-->>L: Pull changes if needed
    L->>F: Push fixes
    U->>U: Merge PR ✅
```

**Commands:**

```bash
# 1. Fork on GitHub (click the Fork button), then:
git clone https://github.com/YOUR-USERNAME/PROJECT.git
cd PROJECT

# 2. Connect to the original repo (called "upstream")
git remote add upstream https://github.com/ORIGINAL-OWNER/PROJECT.git

# 3. Always sync before starting
git fetch upstream
git checkout main
git merge upstream/main

# 4. Create a branch (NEVER work directly on main)
git checkout -b fix-issue-123-empty-input
```

**Branch naming tips:** `fix-login-bug`, `docs-update-install`, `feat-add-dark-mode`

---

#### STEP 6: Set up the project and make sure it works BEFORE your change

```bash
# Example for Node.js
npm install
npm test

# Example for Python
pip install -r requirements.txt
pytest
```

If tests fail **before** you change anything, tell the maintainers or check existing issues. Do not blame yourself.

---

#### STEP 7: Make a SMALL change

**Rules for a good change:**

- One PR = **one purpose**
- Keep it **small** (under about 200 lines changed is ideal)
- Follow the **existing code style**, even if you prefer another style
- Add or update **tests**
- Update **documentation** if behavior changes
- Do not mix formatting changes with logic changes

```mermaid
flowchart LR
    subgraph Bad["❌ Bad PR"]
    A1[Fix bug] --- A2[Reformat 50 files] --- A3[Add new feature] --- A4[Rename variables]
    end
    subgraph Good["✅ Good PR"]
    B1[Fix one bug] --- B2[Add one test]
    end
```

---

#### STEP 8: Commit with a clear message

Good format:

```text
fix: handle empty input in parseConfig

Previously parseConfig crashed when given an empty string.
Now it returns the default config.

Fixes #123
```

**Common prefixes (Conventional Commits):**

| Prefix        | Meaning                             |
| ------------- | ----------------------------------- |
| `feat:`     | New feature                         |
| `fix:`      | Bug fix                             |
| `docs:`     | Documentation only                  |
| `test:`     | Adding or fixing tests              |
| `refactor:` | Code change with no behavior change |
| `chore:`    | Maintenance (dependencies, config)  |

```bash
git add .
git commit -m "fix: handle empty input in parseConfig"
git push origin fix-issue-123-empty-input
```

---

#### STEP 9: Open the Pull Request (PR)

On GitHub you will see a **"Compare & pull request"** button. Click it.

**A great PR description includes:**

```text
## What does this PR do?
Fixes crash when config string is empty.

## Why?
Closes #123. Users reported crash on startup.

## How was it tested?
- Added unit test for empty string
- Ran full test suite locally (all pass)

## Screenshots (if UI change)
(attach)

## Checklist
- [x] I read CONTRIBUTING.md
- [x] Tests added
- [x] Docs updated
```

---

#### STEP 10: Handle review feedback

```mermaid
stateDiagram-v2
    [*] --> Draft: You create PR
    Draft --> Open: Ready for review
    Open --> ChangesRequested: Maintainer asks for edits
    ChangesRequested --> Open: You push fixes
    Open --> Approved: Maintainer approves
    Approved --> Merged: Maintainer merges
    Open --> Closed: Rejected or abandoned
    ChangesRequested --> Closed: No response from you
    Merged --> [*]
    Closed --> [*]
```

**How to react to feedback:**

- ✅ Say thanks, even for harsh-sounding comments
- ✅ Ask questions if you do not understand
- ✅ Fix and push to the **same branch** (the PR updates automatically)
- ✅ Reply "Done" on each comment when fixed
- ❌ Do not argue emotionally
- ❌ Do not disappear for weeks. If busy, say so
- ❌ Do not ping maintainers every day (wait at least 1 week)

> Remember: feedback is about the **code**, not about **you**.

---

#### STEP 11: After merge

- 🎉 Celebrate
- Delete your branch: `git branch -d fix-issue-123-empty-input`
- Sync your fork again
- Pick your next issue
- Over time, help review other people's PRs

```mermaid
flowchart LR
    A[Docs fix] --> B[Small bug fix]
    B --> C[Bigger bug fix]
    C --> D[New feature]
    D --> E[Review PRs]
    E --> F[Triage issues]
    F --> G[Become Maintainer]
```

---

## 3. Part B: Maintaining Your Own Project (So Contributors Come)

People contribute when it is **easy**, **clear**, and **friendly**. Your job is to remove every small barrier.

### 3.1 The Contributor Funnel

```mermaid
flowchart TD
    A[👀 Someone finds your project] --> B{Is README clear?}
    B -- No --> X1[Leaves]
    B -- Yes --> C[Uses the project]
    C --> D{Finds a bug or wants a feature?}
    D --> E{Is there a clear way to report it?}
    E -- No --> X2[Leaves]
    E -- Yes --> F[Opens an issue]
    F --> G{Do you reply fast and kindly?}
    G -- No --> X3[Leaves]
    G -- Yes --> H[Wants to fix it themselves]
    H --> I{Is setup easy and CONTRIBUTING clear?}
    I -- No --> X4[Leaves]
    I -- Yes --> J[Opens a PR]
    J --> K{Is review fast and respectful?}
    K -- No --> X5[Never returns]
    K -- Yes --> L[🎉 Merged and becomes regular contributor]
```

**Every "No" is a lost contributor.** Fix each step.

---

### 3.2 Files Every Project Should Have

```text
my-project/
├── README.md                  ← Front door of your project
├── LICENSE                    ← Legal permission (REQUIRED)
├── CONTRIBUTING.md            ← How to contribute
├── CODE_OF_CONDUCT.md         ← How to behave
├── SECURITY.md                ← How to report security bugs privately
├── CHANGELOG.md               ← What changed in each version
├── AI_POLICY.md (optional)    ← Your rules on AI-generated contributions
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/
│       └── ci.yml             ← Auto tests on every PR
├── docs/                      ← Longer documentation
├── src/
└── tests/
```

```mermaid
flowchart TB
    subgraph Trust["Builds Trust"]
        L[LICENSE]
        S[SECURITY.md]
        CO[CODE_OF_CONDUCT.md]
    end
    subgraph Onboard["Helps People Start"]
        R[README.md]
        C[CONTRIBUTING.md]
        D[docs folder]
    end
    subgraph Quality["Keeps Quality High"]
        IT[Issue templates]
        PT[PR template]
        CI[CI tests]
    end
    Project((Your Project)) --> Trust
    Project --> Onboard
    Project --> Quality
```

---

### 3.3 README.md: The Most Important File

People decide in **30 seconds** if your project is worth their time.

**README template:**

```text
# Project Name

One sentence: what it does and who it is for.

[badges: build status, license, version]

## Why this project?
Short problem and solution (3 to 5 lines).

## Demo
Screenshot or GIF.

## Quick Start
3 to 5 commands that WORK. Test them on a clean machine.

## Usage
Simple examples.

## Documentation
Link to docs.

## Contributing
We welcome contributions! See CONTRIBUTING.md.
Look for issues labeled "good first issue".

## Community
Where to ask questions (Discussions, Discord, etc.).

## License
MIT (or your license)
```

**README checklist:**

- [ ] One-line description at the top
- [ ] Install steps that really work
- [ ] At least one usage example
- [ ] Link to CONTRIBUTING.md
- [ ] License mentioned
- [ ] Badges (optional but nice)

---

### 3.4 CONTRIBUTING.md Template

```text
# Contributing to Project Name

Thank you for your interest! 🎉 Every contribution helps.

## Ways to contribute
- Report bugs
- Improve documentation
- Fix issues labeled "good first issue"
- Review pull requests

## Before you start
1. Search existing issues to avoid duplicates.
2. For big changes, open an issue first to discuss.

## Development setup
1. Fork and clone the repo
2. Install dependencies: (exact commands)
3. Run tests: (exact command)
4. Start the project: (exact command)

## Making changes
1. Create a branch: git checkout -b fix-something
2. Make your change (small and focused)
3. Add or update tests
4. Run linter and tests
5. Commit using Conventional Commits (feat:, fix:, docs:)
6. Open a Pull Request

## Code style
(Tools used: ESLint, Black, Prettier... and how to run them)

## AI-assisted contributions
(State your policy clearly. See Part C of this guide.)

## Review process
We try to respond within 3 to 5 days.
Please be patient and kind.

## Questions?
Ask in Discussions or Discord. No question is silly.
```

---

### 3.5 Issue Templates

**Bug report template** (`.github/ISSUE_TEMPLATE/bug_report.md`):

```text
## Describe the bug
A clear description.

## Steps to reproduce
1.
2.
3.

## Expected behavior

## Actual behavior

## Environment
- OS:
- Version:
- Language version:

## Extra context / logs / screenshots
```

**Feature request template:**

```text
## Problem
What problem are you trying to solve?

## Proposed solution

## Alternatives considered

## Are you willing to implement this?
- [ ] Yes
- [ ] No
```

**Pull Request template** (`.github/PULL_REQUEST_TEMPLATE.md`):

```text
## What does this PR do?

## Related issue
Closes #

## How was it tested?

## Checklist
- [ ] I read CONTRIBUTING.md
- [ ] Tests added or updated
- [ ] Docs updated
- [ ] I understand every line of this change
- [ ] AI tools used? (if yes, describe how)
```

---

### 3.6 Labels That Help People Find Work

| Label                  | Meaning                                     |
| ---------------------- | ------------------------------------------- |
| `good first issue`   | Easy, well explained, perfect for newcomers |
| `help wanted`        | Maintainers want outside help               |
| `bug`                | Something is broken                         |
| `enhancement`        | New feature or improvement                  |
| `documentation`      | Docs work needed                            |
| `question`           | Needs discussion                            |
| `needs reproduction` | Cannot confirm the bug yet                  |
| `wontfix`            | Will not be done (explain why, kindly)      |
| `duplicate`          | Already reported                            |
| `priority: high`     | Important                                   |

**How to write a GOOD "good first issue":**

1. Explain the problem clearly
2. Point to the exact file or function
3. Describe the expected result
4. Say how to test it
5. Say "I am happy to help if you get stuck"

---

### 3.7 Automate with CI (Continuous Integration)

Let robots do boring checks so humans can focus on ideas.

```mermaid
flowchart LR
    A[Contributor opens PR] --> B[GitHub Actions starts]
    B --> C[Install dependencies]
    C --> D[Run linter]
    D --> E[Run tests]
    E --> F[Build project]
    F --> G{All green?}
    G -- Yes --> H[✅ Ready for human review]
    G -- No --> I[❌ Contributor fixes first]
    I --> A
```

Example `.github/workflows/ci.yml` (Node.js):

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run lint
      - run: npm test
```

---

### 3.8 How to Review Pull Requests (As a Maintainer)

```mermaid
flowchart TD
    A[New PR arrives] --> B[Thank the contributor within 1 to 3 days]
    B --> C{CI passing?}
    C -- No --> D[Ask them to fix CI]
    C -- Yes --> E{Follows CONTRIBUTING?}
    E -- No --> F[Politely point to guide]
    E -- Yes --> G[Read the code]
    G --> H{Good quality?}
    H -- Needs work --> I[Give specific, kind feedback]
    H -- Yes --> J[Approve]
    I --> K[Contributor updates]
    K --> G
    J --> L[Merge]
    L --> M[Thank them publicly 🎉]
```

**Review tips:**

- Start with something positive
- Explain **why**, not only "change this"
- Separate **must fix** from **nice to have** (use the word "nit:" for small things)
- If you reject, explain kindly and thank them
- If a PR is stale (no reply for 30 days), politely ask, then close it

---

### 3.9 Be Responsive and Kind

| Action                               | Target             |
| ------------------------------------ | ------------------ |
| First reply to a new issue           | within 1 to 3 days |
| First review of a PR                 | within 3 to 7 days |
| Thank every contributor              | always             |
| Say "no" with reasons                | always             |
| Burnout prevention: set expectations | in README          |

**If you are busy**, say it in your README: *"This project is maintained in spare time. Replies may take up to 2 weeks."* People are understanding when you are honest.

---

### 3.10 Release Process

```mermaid
flowchart LR
    A[Merge PRs into main] --> B[Update CHANGELOG.md]
    B --> C[Bump version<br/>MAJOR.MINOR.PATCH]
    C --> D[Create git tag v1.2.0]
    D --> E[Create GitHub Release]
    E --> F[Publish to npm or PyPI]
    F --> G[Announce]
```

**Semantic Versioning:**

| Change                      | Version example        |
| --------------------------- | ---------------------- |
| Bug fix only                | 1.2.3 → 1.2.4 (PATCH) |
| New feature, nothing breaks | 1.2.4 → 1.3.0 (MINOR) |
| Breaking change             | 1.3.0 → 2.0.0 (MAJOR) |

---

### 3.11 Maintainer Weekly Routine

```mermaid
gantt
    title Weekly Maintainer Routine (about 3 to 5 hours)
    dateFormat  YYYY-MM-DD
    axisFormat  %a
    section Monday
    Triage new issues and label them :a1, 2026-01-05, 1d
    section Wednesday
    Review open PRs                  :a2, 2026-01-07, 1d
    section Friday
    Answer Discussions and questions :a3, 2026-01-09, 1d
    Create 1 new good first issue    :a4, 2026-01-09, 1d
    section Monthly
    Release and update CHANGELOG     :a5, 2026-01-12, 1d
```

---

### 3.12 Choose a License

No license = nobody can legally use your code. **Always add one.**

| License              | In simple words                                                |
| -------------------- | -------------------------------------------------------------- |
| **MIT**        | Do almost anything, just keep my name. Most popular and simple |
| **Apache 2.0** | Like MIT, plus patent protection                               |
| **GPL v3**     | If you use my code, your project must also be open source      |
| **BSD**        | Similar to MIT                                                 |

Use [choosealicense.com](https://choosealicense.com) to pick. (I am not a lawyer. For serious or commercial projects, ask one.)

---

### 3.13 Grow Your Community

- ⭐ Share on Reddit, X/Twitter, LinkedIn, Dev.to, Hacker News (honestly, no spam)
- 📝 Write a blog post about why you built it
- 🏷️ Add GitHub **topics** to the repo (so people find it)
- 💬 Enable **GitHub Discussions** for questions
- 🙌 Add an **All Contributors** list or thank people in release notes
- 🎯 Join events like **Hacktoberfest**
- 📣 Mention good first issues on social media

---

## 4. Part C: Using AI the Proper Way

AI tools (ChatGPT, Claude, Copilot, Cursor, etc.) are **very helpful**, but also the **#1 reason maintainers get frustrated** today, because people submit AI output they did not read or test.

> **Core idea: AI is your assistant. YOU are the author, and YOU are responsible.**

### 4.1 The Responsible AI Workflow

```mermaid
flowchart TD
    A[Understand the issue yourself first] --> B[Check project AI policy in CONTRIBUTING]
    B --> C{AI allowed?}
    C -- No --> D[Write it yourself ✍️]
    C -- Yes or unclear --> E[Use AI for ideas, drafts, explanations]
    E --> F[Read EVERY line of the output]
    F --> G{Do I understand it fully?}
    G -- No --> H[Ask AI to explain, or learn the topic]
    H --> F
    G -- Yes --> I[Match project style and structure]
    I --> J[Run tests, linter, and try it manually]
    J --> K{Works correctly?}
    K -- No --> E
    K -- Yes --> L[Check for license and copied code issues]
    L --> M[Write PR description in YOUR own words]
    M --> N[Disclose AI use if policy requires or if unsure]
    N --> O[Open PR and be ready to answer questions]
```

---

### 4.2 The 10 Rules of Using AI in Open Source

| #  | Rule                                         | Why                                                               |
| -- | -------------------------------------------- | ----------------------------------------------------------------- |
| 1  | **Understand before you submit**       | If a maintainer asks "why this line?", you must answer            |
| 2  | **Read the project's AI policy first** | Some projects ban AI code. Respect it                             |
| 3  | **Test everything yourself**           | AI can invent functions or APIs that do not exist (hallucination) |
| 4  | **Keep PRs small**                     | AI tends to create giant changes nobody can review                |
| 5  | **Follow existing code style**         | AI may use its own style, not the project's                       |
| 6  | **Never paste secrets**                | No API keys, passwords, private code into AI tools                |
| 7  | **Check licenses**                     | AI might reproduce code with an incompatible license              |
| 8  | **Write PR descriptions yourself**     | Maintainers can spot generic AI text, and it wastes their time    |
| 9  | **Be honest about AI use**             | Trust is everything in open source                                |
| 10 | **Do not use AI to spam**              | No mass-generated PRs or issues just to get "contributions"       |

---

### 4.3 Good vs Bad Use of AI

| ✅ Good use                          | ❌ Bad use                                              |
| ------------------------------------ | ------------------------------------------------------- |
| Explain unfamiliar code or concepts  | Copy-paste whole solution without reading               |
| Brainstorm approaches                | Submit PRs for issues you do not understand             |
| Draft tests, then you verify them    | Generate dozens of low-quality PRs                      |
| Fix grammar in your docs or comments | Let AI write fake bug reports                           |
| Help debug an error message          | Argue with maintainers using AI-written replies         |
| Summarize a long issue thread        | Claim AI code is "100% yours and tested" when it is not |
| Suggest better variable names        | Ignore the project's contribution rules                 |

---

### 4.4 Common AI Problems to Watch For

```mermaid
flowchart LR
    AI[AI Output] --> P1[Hallucinated functions<br/>that do not exist]
    AI --> P2[Outdated library versions]
    AI --> P3[Security holes]
    AI --> P4[Over-engineering<br/>too much code]
    AI --> P5[Wrong style]
    AI --> P6[Passing tests by cheating<br/>weak or fake tests]
    AI --> P7[Removing code it did not understand]
```

**Your verification checklist for AI code:**

- [ ] Does every imported library and function actually exist? (check official docs)
- [ ] Does it work with the project's versions?
- [ ] Did it delete or change unrelated code? (read the full `git diff`)
- [ ] Are the tests meaningful, not fake?
- [ ] Any security risks (SQL injection, unsafe input, hard-coded secrets)?
- [ ] Is the code simple enough that I can explain it?

---

### 4.5 How to Prompt AI Well for Contributions

**Weak prompt:**

```text
Fix this bug
```

**Strong prompts:**

```text
I am contributing to an open source Python project that uses pytest and Black.
Here is the function and the failing test: [paste].
Explain why it fails. Do not write the fix yet.
```

```text
Suggest 2 minimal ways to fix this. Keep changes under 20 lines
and follow the existing style shown below: [paste sample].
```

```text
Review my diff below for bugs, edge cases, and style problems.
Do not rewrite it, only list issues: [paste diff]
```

**Good habit:** use AI as a **tutor** first ("explain"), as a **reviewer** second ("find problems in MY code"), and as a **writer** last.

---

### 4.6 Disclosure: Should I Tell Them I Used AI?

```mermaid
flowchart TD
    A[Did I use AI for this PR?] --> B{Does project policy require disclosure?}
    B -- Yes --> C[Disclose exactly as asked]
    B -- No or no policy --> D{Did AI write significant code or text?}
    D -- Yes --> E[Best practice: mention it briefly]
    D -- No, only grammar or small hints --> F[Optional]
```

Simple disclosure example in a PR:

```text
AI usage: I used an AI assistant to help draft the unit tests.
I reviewed and edited them, and ran the full test suite locally.
```

Honesty protects your reputation. Hiding it and getting caught hurts it far more.

---

### 4.7 If You Are a MAINTAINER and Contributors Use AI

Add an **AI policy** section to `CONTRIBUTING.md`:

```text
## AI-assisted contributions
- You may use AI tools, but you are fully responsible for your submission.
- You must understand and be able to explain every change.
- You must test your changes locally.
- Please disclose significant AI assistance in the PR description.
- Low-effort, unreviewed AI-generated PRs will be closed.
- Do not use AI to write issue reports you have not verified.
```

**Add to the PR template:**

```text
- [ ] I understand every line of this PR and can explain it
- [ ] I tested this locally
- [ ] AI tools used (describe, or write "none")
```

---

## 5. Common Mistakes

| Mistake                                                  | Better way                                |
| -------------------------------------------------------- | ----------------------------------------- |
| Huge first PR                                            | Start with docs or a tiny fix             |
| Not reading CONTRIBUTING.md                              | Read it fully first                       |
| Working on `main` branch                               | Always create a feature branch            |
| Not syncing fork                                         | `git fetch upstream` before starting    |
| Skipping tests                                           | Run tests before every push               |
| Asking "Can I work on this?" and starting without answer | Wait for a reply                          |
| Taking feedback personally                               | It is about the code                      |
| Disappearing after opening PR                            | Reply within a week or say you are busy   |
| Maintainer: ignoring issues for months                   | Reply fast, even with "I will look later" |
| Maintainer: no setup instructions                        | Test setup on a fresh computer            |
| Maintainer: harsh review tone                            | Be kind, give reasons                     |
| Using AI blindly                                         | Understand and test every line            |

---

## 6. 30-Day Action Plan

### If you want to CONTRIBUTE

```mermaid
gantt
    title 30-Day Contributor Plan
    dateFormat  YYYY-MM-DD
    axisFormat  Day %d
    section Week 1 Learn
    Learn Git and GitHub basics           :w1a, 2026-01-01, 4d
    Pick 3 projects you use               :w1b, after w1a, 3d
    section Week 2 Explore
    Read README and CONTRIBUTING          :w2a, 2026-01-08, 3d
    Set up project locally                :w2b, after w2a, 4d
    section Week 3 First PR
    Pick a docs or tiny issue             :w3a, 2026-01-15, 2d
    Make change and open first PR         :w3b, after w3a, 5d
    section Week 4 Grow
    Respond to review and get merged      :w4a, 2026-01-22, 4d
    Pick second and third issue           :w4b, after w4a, 3d
```

### If you want to MAINTAIN a project

```mermaid
gantt
    title 30-Day Maintainer Setup Plan
    dateFormat  YYYY-MM-DD
    axisFormat  Day %d
    section Week 1 Foundation
    Write clear README                    :m1a, 2026-01-01, 3d
    Add LICENSE and CODE_OF_CONDUCT       :m1b, after m1a, 2d
    Add CONTRIBUTING.md                   :m1c, after m1b, 2d
    section Week 2 Process
    Issue and PR templates                :m2a, 2026-01-08, 2d
    Set up CI tests                       :m2b, after m2a, 3d
    Create labels                         :m2c, after m2b, 2d
    section Week 3 Welcome
    Create 5 good first issues            :m3a, 2026-01-15, 3d
    Enable Discussions                    :m3b, after m3a, 1d
    Add topics and screenshots            :m3c, after m3b, 2d
    section Week 4 Promote
    Write announcement blog post          :m4a, 2026-01-22, 3d
    Share in communities                  :m4b, after m4a, 2d
    Reply to every issue and PR           :m4c, after m4b, 2d
```

---

## 7. Git Cheat Sheet

```bash
# ---------- SETUP (once per project) ----------
git clone https://github.com/YOU/PROJECT.git
cd PROJECT
git remote add upstream https://github.com/ORIGINAL/PROJECT.git
git remote -v                         # check remotes

# ---------- BEFORE EACH NEW TASK ----------
git checkout main
git fetch upstream
git merge upstream/main               # or: git rebase upstream/main
git push origin main                  # update your fork
git checkout -b my-new-branch

# ---------- WHILE WORKING ----------
git status                            # what changed?
git diff                              # see exact changes
git add file.py                       # stage one file
git add .                             # stage everything (check first!)
git commit -m "fix: clear message"

# ---------- SHARE ----------
git push origin my-new-branch

# ---------- UPDATE YOUR PR AFTER FEEDBACK ----------
# edit files, then:
git add .
git commit -m "address review comments"
git push origin my-new-branch         # PR updates automatically

# ---------- OOPS COMMANDS ----------
git commit --amend                    # fix last commit message
git restore file.py                   # discard changes in a file
git stash                             # temporarily save work
git stash pop                         # bring it back
git log --oneline --graph             # see history nicely
```

```mermaid
flowchart LR
    W[Working Directory<br/>your edits] -- git add --> S[Staging Area]
    S -- git commit --> L[Local Repository]
    L -- git push --> R[Remote Fork on GitHub]
    R -- Pull Request --> U[Upstream Project]
    U -- git fetch upstream --> L
```

---

## 8. Final Checklists

### ✅ Before You Open a PR (Contributor)

- [ ] I read README and CONTRIBUTING.md
- [ ] The issue is assigned or approved for me
- [ ] I worked on a separate branch
- [ ] My change is small and focused
- [ ] I followed the code style
- [ ] Tests pass locally
- [ ] I added or updated tests and docs
- [ ] I understand every line (especially if AI helped)
- [ ] My commit messages are clear
- [ ] My PR description explains what, why, and how I tested
- [ ] I disclosed AI usage if required or appropriate

### ✅ Before You Announce Your Project (Maintainer)

- [ ] README is clear with working quick start
- [ ] LICENSE added
- [ ] CONTRIBUTING.md and CODE_OF_CONDUCT.md added
- [ ] Issue and PR templates ready
- [ ] CI runs tests automatically
- [ ] Labels created, at least 3 to 5 `good first issue` ready
- [ ] SECURITY.md added
- [ ] AI policy written (recommended)
- [ ] Discussions or chat enabled
- [ ] I can commit to replying within a few days

### ✅ AI Safety Quick Check

- [ ] I checked the project's AI policy
- [ ] I read and understood all AI output
- [ ] I verified libraries and functions really exist
- [ ] I tested manually and with automated tests
- [ ] I did not share secrets with AI tools
- [ ] My PR text is in my own words
- [ ] I am honest about AI usage

---

## 🧠 Remember These 7 Things

1. **Start small.** A typo fix is a real contribution.
2. **Read before you write.** CONTRIBUTING.md is your map.
3. **Communicate.** Comment on the issue before you start.
4. **Be patient and kind.** Maintainers are often volunteers.
5. **Make it easy.** (Maintainers) Clear docs and fast replies bring contributors.
6. **AI helps, you own it.** Understand, test, and be honest.
7. **Be consistent.** Small steady contributions beat one big burst.

---

*Happy contributing! 🚀 Every great maintainer started with a first small PR.*
