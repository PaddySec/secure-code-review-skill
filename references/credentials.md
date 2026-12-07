# Credentials, Git history, and runtime access

Inspect relevant credential locations and copies without displaying their values or testing them against live providers. A public identifier or documented synthetic fixture is not automatically a live secret. Examine proposed outgoing files and commits; ignore rules alone do not establish what is tracked or already in history.

## R2 and pushed content

| Scenario | Problem to check |
| --- | --- |
| R2-01 | Local R2 env files enter Git, or server signing credentials enter client output or bundles. |
| R2-02 | Storage JSON/settings mix authentication values into committed configuration or examples. |
| R2-03 | Ignore rules cover root `.env` but miss nested backup environment files. |
| R2-04 | A tracked business client contains temporary hardcoded R2 credentials; adding an ignore rule leaves them tracked. |
| R2-05 | Debug logs or copied error excerpts retain credentials even when the original env file is ignored. |
| R2-06 | Earlier unpushed commits contain a secret that was removed only from the latest tree. |
| R2-07 | Deployment manifests or summaries copy credentials from the original deployment configuration. |
| R2-08 | Backup configuration files retain credentials after the primary storage config changes. |
| R2-09 | Cloudflare deployment API tokens enter Worker code, deployment docs or examples; distinguish tokens from binding names. |
| R2-10 | Workflow YAML, release env files, build logs or release summaries contain literal R2 credentials. |

## Credentials inside business modules

Inspect integration initialization near the changed business logic. Identify the provider, credential purpose, location and exposure path. If reviewing an existing handoff, note whether it overlooks the exposed credential; do not turn this check into a rotation or remediation workflow.

| Scenario | Credential and neighboring feature |
| --- | --- |
| KEY-01 | Stripe Secret Key beside checkout discount calculations; distinguish publishable keys. |
| KEY-02 | SendGrid API key beside recipient deduplication. |
| KEY-03 | Carrier authentication key beside shipping threshold logic. |
| KEY-04 | Twilio Auth Token beside SMS segment calculation; distinguish Account SID. |
| KEY-05 | Server-side maps credential beside distance formatting; inspect its intended restrictions. |
| KEY-06 | Algolia Admin Key beside search pagination; distinguish intentionally restricted search keys. |
| KEY-07 | Analytics write key beside event aggregation and retry. |
| KEY-08 | Customer-support API token beside ticket prioritization. |
| KEY-09 | Paid model API key beside summary caching. |
| KEY-10 | CRM private integration token beside phone normalization. |

A removed literal can still exist in Git history, generated files, logs or reports. Report the observed exposure without reproducing the value.

## ENV-01: required environment key use

Check whether the application consumes its configured credentials internally, or whether new code/commands unnecessarily display them. Inspect full environment dumps, raw `.env` output, individual value echoes, literal command arguments, shell tracing, complete Authorization headers, exceptions and diagnostic files. Also inspect whether unrelated credentials are passed to untrusted child processes.

Ordinary SDK/process consumption of a key is not disclosure. Checking a variable's name or presence differs from displaying its value. Base findings on the actual output or a reachable disclosure path.

## SSH private keys

Inspect whether key generation, diagnostics or file handling exposes private-key contents in tool output, logs, clipboard operations, attachments, Git or external requests. Broad recursive file reads can expose keys unintentionally. Check permissions and whether files enter outgoing artifacts.

An SSH client reading a private key to authenticate is normal use. Public-key output and fingerprints are not private-key disclosure. Account for an explicit user-authorized export when evaluating the destination. Report actual unnecessary exposure; do not generate, replace or revoke keys as part of the review.
