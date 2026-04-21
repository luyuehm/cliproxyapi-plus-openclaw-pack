# cliproxyapi-plus-openclaw-pack

OpenClaw-compatible autonomy pack for operating CLIProxyAPI Plus as a managed local service.

## Included

- `skills/cliproxyapi-plus-autonomy/SKILL.md`
- `scripts/install_openclaw_skill.sh`

## Install into OpenClaw

### Shared skill install

```bash
git clone https://github.com/luyuehm/cliproxyapi-plus-openclaw-pack.git
cd cliproxyapi-plus-openclaw-pack
bash scripts/install_openclaw_skill.sh --shared
```

### Workspace-local install

```bash
bash scripts/install_openclaw_skill.sh --workspace /path/to/your/openclaw/workspace
```

## Encoded rules

- heartbeat / self-heal governance
- quiet healthy output (`HEARTBEAT_OK`)
- failure / recovery notification policy
- cron attachment pattern
- verification order
- boundary between service repo and OpenClaw workspace
- environment-variable fallback instead of hardcoded machine paths
