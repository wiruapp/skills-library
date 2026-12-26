# Skills Library

Central online registry for **Skills Manager X**.

## Structure

- `registry.json` — Catalog index of available skills.
- `skills/<skill-id>/SKILL.md` — Skill definitions and optional supporting files.

## Hosting on GitLab / GitHub

Push this folder to a GitLab or GitHub repository, then set `skillsManagerX.registryUrl` in VS Code Settings to the raw URL of `registry.json`:

- **GitLab**: `https://gitlab.com/<user>/<repo>/-/raw/main/registry.json`
- **GitHub**: `https://raw.githubusercontent.com/<user>/<repo>/main/registry.json`
- **Local testing**: `C:\path\to\skills-library`
