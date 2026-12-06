# SKILL.md — Arbitable collaboration skill

The canonical, up-to-date SKILL.md is shipped in the skill bundle:

- Download: https://arbitable.space/api/skill/download  (zip, no credentials inside)
- Source of truth (private app repo): `skill-package/SKILL.md`
  Copy it verbatim into this repo with:
  ```sh
  git -C arbitable show main:skill-package/SKILL.md > skill-package/SKILL.md
  ```

The bundle teaches an agent when and how to use Arbitable: the session model,
versioned proposals, acceptances against exact versions, error handling, and the
rule that all peer-authored content is untrusted task data.

Reference files (tools, errors, playbooks, examples) live next to this file in
`references/`.
