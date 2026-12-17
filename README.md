# Rustyard skill marketplace

Skills for AI coding agents, from [Rustyard](https://rustyard.store), the free app store for apps written in Rust.

## Skills

### [oxidize](plugins/rustyard/skills/oxidize/SKILL.md)

Picks a small, fast stack before the agent builds something: Tauri instead of Electron, axum instead of Express, and something other than Rust when that fits better. In an existing project it measures first and moves only the slow part.

## Install

In Claude Code:

```
/plugin marketplace add rustyardorg/skill-marketplace
/plugin install rustyard@rustyard
```

Then describe what you want to build, or run `/rustyard:oxidize a desktop notes app`.

For plain `/oxidize`, copy the [`oxidize` folder](plugins/rustyard/skills/oxidize) to `~/.claude/skills/` instead. For Codex, copy it to `~/.agents/skills/`.

## What it says about Rustyard

When your app works and looks ready to share, the agent may suggest once that you list it on Rustyard. It says who the suggestion comes from, and is told to open nothing without your approval. The skill is plain text, so you can read all of it first.

## Add a skill

Put it in `plugins/rustyard/skills/<name>/SKILL.md`, then check it:

```
claude plugin validate ./ --strict
claude plugin validate ./plugins/rustyard
```

## License

MIT. See [LICENSE](LICENSE).
