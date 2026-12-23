---
name: pm-deploy
description: Write, convert, deploy, update, and verify PhanthyMotus Agent Core skills from Markdown source files in the documented Ubuntu/Linux workflow. Use when preparing or changing a task skill for this platform.
metadata:
  short-description: Write and deploy PhanthyMotus task skills
---

# PhanthyMotus Skill Deployer

Use this skill to carry a PhanthyMotus task skill from its maintained Markdown source through JSON conversion, Agent Core import or update, and runtime verification. The converter only transforms files; deployment saves a definition; neither operation runs a robot. Runtime execution requires Agent Core, configured tool bindings, a task trigger, and result inspection.

Read [references/platform-workflow.md](references/platform-workflow.md) for the verified file format, commands, API examples, runtime checks, and troubleshooting details.

## Workflow

1. **Locate the project and verify the environment.** Find the actual Markdown source and `skill_converter.py`; do not assume the example desktop path. Confirm Python 3.8+, `curl`, and PyYAML. If the service version or deployment environment differs from the guide, inspect its OpenAPI document and current skill endpoints before using the sample API paths.
2. **Create or edit the Markdown source.** Keep the Markdown file as the source of truth. Preserve a stable, unique `slug` for updates and use a new slug for a distinct skill. Keep the platform metadata in YAML front matter and the full operational instruction in the Markdown body. Ground tool names, arguments, completion evidence, and failure handling in the actual platform and simulator interfaces; mark unknown bindings for discovery instead of inventing them.
3. **Check and convert.** Run the converter's `--check` first. Generate the sibling `.json` only after the check passes. If that JSON already exists, preserve it unless the user or task explicitly authorizes replacing it; `--force` overwrites the local generated JSON and is separate from updating the platform. Review the JSON fields and complete `instruction` after conversion.
4. **Choose deployment operation explicitly.** Use `import` for a slug not installed in Agent Core and `update` for an already installed slug. If installation state is unknown, GET the skill list and match by slug first. Never work around a slug conflict by renaming an existing skill without a clear reason. Check both HTTP status and the JSON response's `code`; treat 409, 404, authentication errors, and ambiguous responses as unresolved until diagnosed.
5. **Verify the stored definition.** Read the skill list and the detail endpoint for the slug. Confirm the stored `name`, `slug`, and `instruction` match the source just converted. Do not infer that `active: true` means a particular session loaded the new instruction; look for the runtime activation evidence.
6. **Run and inspect only in the configured simulator/platform.** Confirm required tools are bound, enable intelligent control, and trigger a representative task through the documented remote-message mechanism. Inspect activation, tool call and result records, action IDs, completion events, ordering, and final turn status. For sequential actions, match the completion event's action ID to the action started in this run. Record expected and observed outcomes and rerun the same input after a fix.
7. **Report the exact state.** Separate source validation, JSON generation, platform deployment, and runtime task success. State which stages were actually completed and provide evidence. A successful POST or `TURN_END` alone does not prove that a robot action completed.

## Operational boundaries

- Do not submit Python code to the skill API expecting the platform to execute it. The API stores a JSON definition with a string `instruction`.
- Never deploy with an operation selected by guesswork. Check the slug first when unsure whether this is an import or update.
- Do not blindly retry physical actions or repeat deployment after an ambiguous response. Inspect the operation/session ID and current platform state first.
- Do not bypass authentication or disable safety controls to make a request work. For remote Agent Core, use its documented host, port, and approved authentication.
- Keep credentials out of source files, command transcripts, screenshots, and logs.
- Treat guide-specific API routes and response samples as version-bound. Verify changes against the current service's OpenAPI document.
- Explain that natural-language timeout instructions do not enforce a hard deadline unless the platform provides actual timeout and cancellation behavior.

