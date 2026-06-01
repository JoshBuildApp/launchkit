# Contributing to LaunchKit

Thanks for helping make LaunchKit better! Adding a skill is easy.

## Add a new module skill

1. **Copy an existing skill folder** under `skills/` (e.g. `skills/web-seo/`) to a new name like `skills/web-performance/`.
2. **Edit the frontmatter** in `SKILL.md`:
   ```yaml
   ---
   name: web-performance          # must match the folder name, lowercase + hyphens
   description: Use when ...       # WHEN to use it + trigger words. This is how Claude decides to load it.
   ---
   ```
   The `description` is the most important line — be specific and include the words a user would actually say.
3. **Follow the shape** every LaunchKit skill uses:
   - A one-line purpose
   - `## Global default` — advice that works anywhere
   - `## 🇮🇱 Israel` — Israel-specific rules (only if relevant)
   - `## Checklist` — a short, tickable list
4. **Keep it focused.** One skill = one job. If it's getting long, split it.
5. **Register it** in the roadmap section of `README.md` (move it from "Roadmap" to the table).

## Style

- Plain language. Short sentences. Real, actionable advice — not fluff.
- Don't dump huge reference docs inline; link out or add a supporting file in the skill folder.
- Test it: install locally and ask Claude a question that should trigger the skill.

## Pull requests

- One skill (or one clear fix) per PR.
- Describe what the skill does and the trigger phrases you tested.

## Local testing

```bash
/plugin marketplace add /absolute/path/to/your/launchkit
/plugin install launchkit@launchkit
```

Then ask Claude something in the skill's domain and confirm it loads.
