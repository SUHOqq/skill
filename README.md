# Reusable Agent Skills

This repository contains two reusable skills:

- `pm-deploy`: prepare, convert, deploy, and verify PhanthyMotus Agent Core skills.
- `ros2-plan`: turn robot goals into reviewable ROS 2 task plans.

## Use in Codex

Clone this repository, then make its skill folders available in the Codex project:

```bash
git clone <repository-url>
mkdir -p <your-project>/.agents/skills
cp -a <repository>/\.agents/skills/. <your-project>/.agents/skills/
```

Alternatively, copy only the desired skill folder from `.agents/skills/` into
your project's `.agents/skills/` directory. Restart or refresh Codex so it can
discover the skills. For user-wide installation, place them in
`~/.agents/skills/` instead.

Each skill's `SKILL.md` is its source of truth. Keep supporting files beside
the skill because `pm-deploy` links to its `references/platform-workflow.md`.

