# Lisa Skills Hub

Official skill catalog for **Lisa / LisaAI** — a voice-first Android AI companion.

## Skill formats

- **Mobile skills**: one markdown file per skill in `skills/<name>.md` with lightweight
  frontmatter (`name`, `description`) plus a Hinglish playbook body.
- **Marketplace skills**: one folder per skill in `skills/<name>/` containing
  `skill.json` and either a prompt (`SKILL.md`) or a Python helper (`skill.py`).

All copied skills, manifests, IDs, metadata and documentation are branded for Lisa.

## Integrity files

- `manifest.json` — catalog consumed by LisaAI (`LisaSkillsRepository`). Each entry's
  `sha256` is the SHA-256 of the LisaAI integrity payload:
  `id`, `name`, `version`, `summary`, `promptHint`, `enabledByDefault` joined in that
  order with newlines. The digest itself is not part of the payload.
- `index.json` — human/tooling index with each skill's type, source, path, manifest
  digest, and SHA-256 for every copied skill file. It also records `fileHashes` for all
  repository content files.

## LisaAI integration

- Raw manifest URL:
  `https://raw.githubusercontent.com/akashtyagi534-tech/lisa-skills-hub/main/manifest.json`
- Repository: [akashtyagi534-tech/lisa-skills-hub](https://github.com/akashtyagi534-tech/lisa-skills-hub)
