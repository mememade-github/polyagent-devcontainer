# Polyagent DevContainer

DevContainer template for running multiple AI coding agents (Claude Code · Codex CLI · Antigravity CLI) in parity on the same project. The container is workspace-scoped, not a security sandbox — see [REFERENCE.md § Privilege boundary](REFERENCE.md#privilege-boundary) for the docker.sock / docker-group implications.

Shared duties live in one hand-maintained `AGENTS.md` that all three agents read; [PROJECT.md](PROJECT.md#polyagent-parity-model) shows what is hand-maintained per vendor and what `scripts/sync-agents-mirror.sh` generates.

Behavioral foundation: the five axes of [UFE (Universal-First Engineering)](https://github.com/Miyamoto-Renya/UFE) (Ground Before Designing · Universal Structure and Domain Closure · Hardest-First Descent · Invariant-Preserving State and Failure Symmetry · Lean Falsification and Mandatory Double-Check), restated in this template's words as behavioral rules 1–5 in `AGENTS.md` with the other shared duties, and Clean Code principles and design smells (after Robert C. Martin) in rules 5 and 6 and the Automated workflow. Claude reads `AGENTS.md` through `@AGENTS.md` in `CLAUDE.md`; Codex and Antigravity read `AGENTS.md` directly. `AGENTS.md` §Context states how each agent loads `PROJECT.md` and the project rules.

## Requirements

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) or Docker Engine with Compose v2 (both paths)
- [VS Code](https://code.visualstudio.com/) + [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) (path A only)

## Quick start

```bash
git clone https://github.com/mememade-github/polyagent-devcontainer.git my-project
cd my-project
cp .devcontainer/.env.example .devcontainer/.env
```

In `.devcontainer/.env`, `COMPOSE_PROJECT_NAME` is the project and volume prefix
(for example, `my-project`), `CONTAINER_NAME` is the container name used by
`docker exec` below (for example, `my-project-dev`), and `IMAGE_NAME` is the
image repository name (for example, `my-project`). All three identifiers must
be unique per instance on a shared Docker host; set `COMPOSE_PROJECT_NAME` in
`.devcontainer/.env` so Compose does not fall back to the folder name
`devcontainer`. The other settings are listed in
[Configuration](REFERENCE.md#configuration-devcontainerenv).

**A: VS Code.** Attach does not apply `devcontainer.json`.

```bash
code .
# VS Code: Ctrl+Shift+P → "Dev Containers: Reopen in Container"
# First build ~3-5 min.
```

**B: Docker Compose.** Run from the repository root:

```bash
docker compose --env-file .devcontainer/.env -f .devcontainer/docker-compose.yml build
docker compose --env-file .devcontainer/.env -f .devcontainer/docker-compose.yml up -d
docker exec -it my-project-dev bash
```

For settings, operations, and differences between A and B, see [DevContainer lifecycle](REFERENCE.md#devcontainer-lifecycle).

### Agents and first login

Run an agent inside the container:

```bash
claude --dangerously-skip-permissions
codex exec --skip-git-repo-check --dangerously-bypass-approvals-and-sandbox "<prompt>"
agy
```

On first run, `claude` prompts interactive login and Codex needs
`codex login --device-auth` once. For `agy`, sign in at the printed Google URL
and follow the terminal prompts. Some models require a paid Google AI Pro or
Ultra plan and may not be included in free trials; after sign-in,
`agy models` lists the available models. All three credentials persist in named volumes.

Codex compatibility and project trust details are covered in [Codex sandbox bypass](REFERENCE.md#codex-sandbox-bypass-devcontainer-only).

## What's included

| Component | Contents |
|-----------|----------|
| AI agents | Claude Code · Codex CLI · Antigravity CLI (`agy`) |
| Governance roles | evaluator, wip-manager (Claude agents, mirrored as skills for Codex and Antigravity; see [Governance roles](REFERENCE.md#governance-roles)) |
| Hooks | session-start, pre-push-gate (Antigravity runs the Claude hooks through `.agents/hooks/claude-hooks-adapter.sh`) |
| Skills | /status, /verify, typesafe-ai |
| Tools | ripgrep, fd, fzf, jq, tmux, gh, docker CLI, uv, and the others in [Pre-installed tools](REFERENCE.md#pre-installed-tools) |

For the optional TypeSafe API key, see [REFERENCE.md §TypeSafe (optional)](REFERENCE.md#typesafe-optional).

## Customizing for your project

After the first container start, ask any of the agents:

```
Initialize this project. Ask me about: project name, languages/frameworks,
required services, server info, test framework, CI/CD,
commit message language. Then update CLAUDE.md/AGENTS.md/PROJECT.md/
REFERENCE.md, .devcontainer/.env, and
.claude/rules/project/. Then run bash scripts/sync-agents-mirror.sh and
bash .devcontainer/verify-template.sh, and report what ran, what failed,
and what did not run.
```

During initialization, leave `.claude/settings.json`, `.codex/hooks.json`, `.agents/hooks.json`, `.agents/hooks/`, `.devcontainer/Dockerfile`, and agent frontmatter unchanged because they define hook, build, and role contracts. This holds for initialization only: [Project setup file](REFERENCE.md#project-setup-file) describes the Dockerfile line a project adds for its own startup steps, and [UPGRADING.md](UPGRADING.md) how customized files are merged on upgrade. Start every rule file in `.claude/rules/project/` with the three frontmatter lines `---`, `trigger: always_on`, `---`, or Antigravity silently skips that file; a rule in a subfolder also needs that folder registered in `.agents/rules.json` ([Registering deeper rule folders](REFERENCE.md#registering-deeper-rule-folders)). Customize the six update targets named before “Then run” in the prompt above, while `scripts/sync-agents-mirror.sh` and `.devcontainer/verify-template.sh` are commands rather than update targets. `verify-template.sh` does not judge whether the content you write during initialization is correct or complete; [Verification](REFERENCE.md#verification) lists what it covers.

## Vendor parity sync

After editing `.claude/`, run `bash scripts/sync-agents-mirror.sh` (`--dry` only
reports drift). See [Polyagent parity](REFERENCE.md#polyagent-parity).

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Files invisible or container is unhealthy | A: use Reopen in Container. B: set `HOST_WORKSPACE_PATH` to a project path accessible to the Docker daemon. See [Configuration](REFERENCE.md#configuration-devcontainerenv). |
| Reopen menu missing | Install the Dev Containers extension |

For a failed build, re-authentication, an ignored Antigravity rule, `.agents/`
drift, and other symptoms, see [REFERENCE troubleshooting](REFERENCE.md#troubleshooting).

## License

Licensed under the MIT License. See [LICENSE](LICENSE).
