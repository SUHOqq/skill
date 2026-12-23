# PhanthyMotus Platform Workflow

These procedures reflect the verified Ubuntu/Linux Agent Core and Generic Simulator workflow described in `welcome_guest/skill_deployment_guide.md`. Confirm the live service's OpenAPI documentation when the platform version, host, or API is different.

## Source and generated files

Maintain a Markdown file with YAML front matter. The converter reads that header and stores the non-empty Markdown body as the JSON string field `instruction`.

```markdown
---
slug: navigate_guide
name: 机器人导航讲解
oneLiner: 导航至指定地点并进行讲解
description: 接收目标地点和讲解内容，确认到达后播报
requiredTools: []
---

# 导航讲解 Skill

Describe validated inputs, real tool calls, dependencies, observable completion, and failure behavior here.
```

Required fields: `slug`, `name`, `oneLiner`, and non-empty body. Optional fields include `description` and `requiredTools` (a list). The slug is the platform identifier, not necessarily the filename. Keep it stable for an update. The converter rejects unsupported header fields, duplicate YAML keys, invalid slug/tool syntax, and overlong fields. It writes a sibling JSON file and does not contact the robot or Agent Core.

Check the converter and dependencies:

```bash
python3 --version
curl --version
python3 -c "import yaml; print(yaml.__version__)"
```

If PyYAML is missing, install it in the active Python environment. On Ubuntu/Debian system Python, the guide gives `sudo apt install python3-yaml`; in a virtual environment, use `python3 -m pip install PyYAML`.

Run from the project directory or pass real paths:

```bash
python3 skill_converter.py --check task.md
python3 skill_converter.py task.md
```

The second command refuses to overwrite an existing sibling JSON. After preserving or reviewing the current file, use `python3 skill_converter.py --force task.md` only when replacement is intended. This local file overwrite is independent of the API operation. Check the resulting JSON and complete instruction, for example:

```bash
python3 -c "import json; print(json.load(open('task.json', encoding='utf-8'))['instruction'])"
```

Quoted paths are needed when paths contain spaces. Absolute paths also work:

```bash
python3 "$HOME/桌面/robot_skills/skill_converter.py" --check "$HOME/桌面/robot_skills/task.md"
```

## Agent Core endpoints

The guide's verified local service base URL is `http://127.0.0.1:15678`. `127.0.0.1` means the machine where the command runs. If the service runs elsewhere or uses another port, use the reachable host and port and the service's documented authentication.

Useful read endpoints:

- `GET /api/skills` — list installed skills and inspect slugs/active state.
- `GET /api/skills/{slug}` — inspect a skill definition and full instruction.
- `GET /api/openapi.json` — check API routes and constraints for this service version.

First installation uses `POST /api/skills/import`:

```bash
curl --noproxy "*" -sS \
  -X POST "http://127.0.0.1:15678/api/skills/import" \
  -H "Content-Type: application/json" \
  --data-binary @task.json
```

Updating a known installed slug uses `POST /api/skills/update`:

```bash
curl --noproxy "*" -sS \
  -X POST "http://127.0.0.1:15678/api/skills/update" \
  -H "Content-Type: application/json" \
  --data-binary @task.json
```

`--noproxy "*"` is useful for this local endpoint to avoid proxy routing. The import route may report `already: true` for an identical installed skill; a conflicting same slug can return HTTP 409 and should be handled as an update when appropriate. Update success in the documented example returns `code: 200`; update of an absent slug may return 404. Always inspect HTTP status and response body together. A successful request only stores the definition.

## Runtime verification

In the simulator canvas, bind the tools listed by the skill, enable intelligent control, and send a representative task through `remote_message` (for example via `send_message`). For the welcome example, `remote_message` connects to `decision_core`, then `decision_core` is bound to TTS and arm. These are example bindings, not universal names; inspect the actual canvas and tool interfaces for other tasks.

Review the ACTIVITY log/session details for:

- `activate_skill`: evidence that this run loaded the skill instruction;
- `MCP_CALL` and `MCP_RESULT`: actual tool names, arguments, and returned state;
- action start and completion events: match the current action ID and verify terminal state;
- `arm.read` or equivalent telemetry: compare actual state with the goal when applicable;
- `finish` and `TURN_END`: decision loop completion, which by itself does not establish task success.

If visible logs lack completion evidence, the guide suggests inspecting `GET /api/history/sessions?limit=5`, selecting the relevant session ID, and then reading `/api/history/sessions/{id}`. Confirm ordering and ID correspondence; do not treat a previous action's completion as evidence for the current run.

After modifying business logic, repeat all three: save Markdown, regenerate JSON, update the platform skill. Then run the same regression input and a normal-path input and verify that tool order and completion evidence are correct. Keep limitations explicit: unverified error branches, hard deadlines, actual robot posture, or structured result behavior remain unverified unless the platform exposes and you observe them.

## Troubleshooting map

| Symptom | Check |
| --- | --- |
| Python or Markdown not found | `pwd`, `ls`, and the actual file path/name |
| `ModuleNotFoundError: yaml` | Install PyYAML in the Python environment that runs the converter |
| YAML delimiters or required field errors | First and closing `---`; required fields; non-empty Markdown body |
| Unsupported field or bad `requiredTools` | Exact supported spelling; YAML list syntax such as `requiredTools: []` |
| Existing JSON blocks conversion | Preserve/review it, then explicitly choose `--force` if replacement is intended |
| curl connection failure or empty output | Check HTTP headers/status with `curl --noproxy "*" -sS -i http://127.0.0.1:15678/api/skills`; confirm host/port/service |
| HTTP 409 | Check slug and installed state; use update for changed existing skill |
| Update reports 404 | Compare slug with skill list; import only if truly absent |
| 401/403 | Follow the service's authentication requirements; do not disable auth |
| Platform still has old instruction | Confirm update ran, then inspect detail endpoint's `instruction` |
| Skill not activated or wrong tool called | Check slug, loaded activation event, actual tool bindings, instruction, and tool schema |
| Action failure or ambiguous completion | Inspect `MCP_RESULT`, driver error, action ID and matching completion event before retry |
| Text promises timeout but action runs longer | Verify platform-enforced timer and cancellation support; prose alone is not a hard timeout |

