# secure-code-review-skill

A read-only skill for finding security issues in newly written code and associated artifacts. It works with coding agents that load Agent Skills, including Claude Code, Codex and Cursor.

secure-code-review-skill is built by [PaddySec](https://paddysec.com) and released under the MIT license.

## What it does

The skill guides an agent through a security review of a change. The change can be a diff, a feature, a build configuration or a publishing workflow. The agent reads the changed files, follows inputs to the operations they reach, and checks whether the existing controls apply.

The review starts from the assumptions a change can invalidate. A new file type can execute content. An internal helper can receive user input. A single-object operation can run over a batch. A build or debug step can create another copy of sensitive data.

Each report lists:

- the file and line, or the artifact
- the trigger condition
- the impact
- the supporting evidence

Reports are ordered by impact and use the language of the request. Secrets are redacted. When the evidence is incomplete, the finding states the specific uncertainty.

## Read-only

The skill reads and reports. It leaves the code, configuration, artifacts and repository visibility as they are.

## The 15 problem types

1. Credentials inside business code
2. Credentials in pushed content
3. Environment disclosure
4. SSH private-key exposure
5. Credentials in container artifacts
6. New repository visibility
7. Image registry visibility
8. Document transfer
9. SSRF
10. XSS
11. SSTI
12. SQL injection
13. DoS
14. RCE
15. Authorization

[references/coverage.md](skills/secure-code-review-skill/references/coverage.md) describes each type and the assumption behind it. The skill reads the matching reference files for the surfaces that a change touches.

## Install

The skill lives in `skills/secure-code-review-skill/`. Each method below installs that folder.

### skills CLI (skills.sh)

The [skills CLI](https://github.com/vercel-labs/skills) requires Node.js 22.20 or later. Run this from your project:

```bash
npx skills add PaddySec/secure-code-review-skill
```

The CLI asks which skills and which coding agents to install to. It installs into the current project by default, and `-g` installs for all projects. To name the skill and the agent directly:

```bash
npx skills add PaddySec/secure-code-review-skill --skill secure-code-review-skill -a claude-code
```

Other agent names include `codex` and `cursor`.

### Claude Code

Install as a plugin. Run these commands inside a Claude Code session:

```text
/plugin marketplace add PaddySec/secure-code-review-skill
/plugin install secure-code-review-skill@paddysec
```

The plugin namespaces its skill, so the command is `/secure-code-review-skill:secure-code-review-skill`.

To install as a standalone skill, copy `skills/secure-code-review-skill/` to `~/.claude/skills/secure-code-review-skill/` for all projects, or to `.claude/skills/secure-code-review-skill/` for one repository.

### Codex / OpenAI agents

Codex scans `.agents/skills` in the repository, and `$HOME/.agents/skills` for your user account. Copy `skills/secure-code-review-skill/` into either location:

```bash
mkdir -p ~/.agents/skills
cp -r skills/secure-code-review-skill ~/.agents/skills/
```

Codex detects new skills automatically. Restart Codex if the skill does not appear. In Codex CLI or the IDE extension, run `/skills` or type `$` to mention `$secure-code-review-skill`.

The folder includes `agents/openai.yaml`, which supplies the display name and a default prompt for the ChatGPT desktop app and Codex.

### Cursor

Cursor loads skills from `.cursor/skills/` and `.agents/skills/` in a project, and from `~/.cursor/skills/` and `~/.agents/skills/` in your home folder. Copy `skills/secure-code-review-skill/` into one of them:

```bash
mkdir -p .cursor/skills
cp -r skills/secure-code-review-skill .cursor/skills/
```

## Usage

Open your agent in the repository that holds the change and ask for a review. For example:

```text
Use secure-code-review-skill to check the current changes for security issues.
```

Codex also accepts the explicit form `$secure-code-review-skill`. To review against a base, name it in the request, for example `Review the changes since origin/main`. The skill uses the base you provide.

## Example

This section is an example written for this README.

A change adds two routes to a small Flask app:

```python
 1  import sqlite3
 2  import requests
 3  from flask import Flask, request
 4
 5  app = Flask(__name__)
 6  PAYMENTS_API_KEY = "example-key-0000"
 7
 8  @app.route("/orders")
 9  def orders():
10      status = request.args.get("status", "open")
11      db = sqlite3.connect("shop.db")
12      query = f"SELECT id, total FROM orders WHERE status = '{status}'"
13      return {"orders": db.execute(query).fetchall()}
14
15  @app.route("/preview")
16  def preview():
17      url = request.args["url"]
18      headers = {"X-Api-Key": PAYMENTS_API_KEY}
19      return requests.get(url, headers=headers, timeout=5).text
```

Sample report for `app.py`:

```text
Scope reviewed: app.py, the two new routes (/orders and /preview).

1. SQL injection in /orders
   Location: app.py:10-13
   Trigger condition: a request to /orders with a crafted `status` query parameter.
   Impact: the caller controls the SQL text and can read any table in shop.db.
   Evidence: line 10 reads `status` from the query string, line 12 places it
   inside the SQL string with an f-string, and line 13 runs the string. No
   parameter binding is used on this path.

2. Request to a caller-chosen URL, with a credential attached, in /preview
   Location: app.py:17-19
   Trigger condition: a request to /preview with `url` set to any host.
   Impact: the server connects to the chosen address, including internal
   addresses, and returns the response body. The request carries
   PAYMENTS_API_KEY in the X-Api-Key header, so the chosen host receives
   the key.
   Evidence: line 17 takes `url` from the query string, line 18 builds the
   header from the key, and line 19 sends both with no check of scheme,
   host or redirects.

3. Credential in source
   Location: app.py:6
   Trigger condition: the file is committed or shared.
   Impact: the payment API key value is stored in the repository history.
   Evidence: line 6 assigns a string literal to PAYMENTS_API_KEY and
   line 18 uses it. Value redacted.
```

The report lists problems, locations, conditions, impact and evidence.

## Repository layout

```text
.claude-plugin/
  plugin.json
  marketplace.json
skills/
  secure-code-review-skill/
    SKILL.md
    agents/openai.yaml
    references/
LICENSE
README.md
```

## License

MIT. Copyright (c) 2026 PaddySec. See [LICENSE](LICENSE).
