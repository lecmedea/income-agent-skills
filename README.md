# Universal Skills Bundle

Portable bundle of the installed agent skills for:

- ChatGPT / Codex
- Claude Code
- Grok
- DeepSeek Harness
- Kimi

The bundle uses the standard `SKILL.md` format. The skill content is kept in
`skills/`; adapters in `adapters/` explain the installation path for each host.

## Install

```bash
# ChatGPT / Codex
cp -R skills/* ~/.agents/skills/

# Claude Code
cp -R skills/* ~/.claude/skills/

# Grok
cp -R skills/* ~/.grok/skills/
```

For DeepSeek Harness and Kimi, use the host-specific instructions in
`adapters/deepseek-harness/` and `adapters/kimi/`. If the host exposes a custom
skills directory, point it at this repository's `skills/` folder.

## Contents

The bundle includes the three requested GitHub sources, all 173 Headcount
skills, and the seven LobeHub skills installed for this workspace. See
`skills/manifest.json` for source, version and destination metadata.

## Safety

No credentials, tokens, Market CLI state, or local workflow secrets are included.
External service setup and credential configuration remain the responsibility of
the user and are never performed by the skill bundle itself.

## Licensing

Upstream skill files remain in their original directories. See
`NOTICE.md` and each skill's own license/metadata for attribution and usage
terms.
