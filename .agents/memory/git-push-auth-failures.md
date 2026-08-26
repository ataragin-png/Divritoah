---
name: Git push authentication failures
description: What "terminal prompts disabled" or "Bad credentials" on git push usually means in this environment.
---

When `git push` (or embedding `${GITHUB_TOKEN}` in the remote URL) fails with `unable to read askpass response from 'replit-git-askpass'` / `terminal prompts disabled`, or GitHub responds `Bad credentials` / `Invalid username or token. Password authentication is not supported`, this is almost always an expired or revoked `GITHUB_TOKEN` secret — not a bug in the push command or git config.

**Why:** Personal access tokens (classic or fine-grained) expire or get revoked independently of the project; the stored secret then silently stops working for both the `gitPush` codeExecution callback and raw `git push`.

**How to apply:** Confirm with `curl -s -H "Authorization: Bearer $GITHUB_TOKEN" https://api.github.com/user` — a 401/"Bad credentials" confirms the token itself is dead. Use `requestSecrets` (environment-secrets skill) to ask the user for a fresh token (Settings → Developer settings → Personal access tokens → generate with `repo` scope), then retry `git remote set-url origin https://${GITHUB_TOKEN}@github.com/<owner>/<repo>.git && git push`. Reset the remote URL back to the plain (no-token) form afterward so the token isn't left embedded in `.git/config`.
