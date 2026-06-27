# fleet-alfi

> GPU Compute — vLLM, Qwen, TutorAgents, model serving

Part of the **Based Agent Systems** 6-agent DuplexOmni fleet.

## Profile

| Field | Value |
|-------|-------|
| Layer | Compute |
| Model | z-ai/glm-5.2 |
| Machine | spark-3080 (Tailscale 100.113.233.63) |
| Tailscale | Tailscale 100.113.233.63 |

## Duties

- vLLM serving
- Qwen inference
- TutorAgents
- GPU workload management

## Structure

```
config/
  profile.yaml      # Profile config (model, role, toolsets)
  .env.template     # Required env vars (no secrets)
skills/             # Profile-specific skills (SKILL.md files)
scripts/            # Automation scripts
.github/workflows/  # CI/CD — validates config + skills on every push
```

## CI/CD

GitHub Actions validate `config/profile.yaml` schema and skill frontmatter on
every push to `main`. A sync job notifies when skills are ready to pull into
the live profile.

## Usage

```bash
# Clone to profile workspace
git clone https://github.com/basedagent/fleet-alfi.git
# Sync skills into the live profile
hermes -p alfi skills sync --from fleet-alfi
```

## Fleet

This is one of 6 fleet profiles: `cortex` · `semie` · `prometheus` · `navigo` · `aegis` · `alfi`

See [AGENTOS.md](https://github.com/basedagent/fleet-devops) for the canonical operating contract.
