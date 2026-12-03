# project-builder-skills

The agent skill for [Project Builder](https://schematics.pbuilder.dev) and its `builder` CLI. It tells an AI coding agent how to run a schematic, how to choose one for a task and when to write a new one.

## Install

```bash
npx skills add Project-Builder-Schematics/project-builder-skills@v<version> --agent <agent>
```

Use the tag that matches your `builder --version`: every `builder init` prints this command with the right version. An agent that `npx skills` does not list can use `--agent universal`, which installs the skill under `.agents/skills/pbuilder/`.

For Claude Code, `builder init` writes the same skill into `.claude/skills/pbuilder/` itself, and `builder init --force` refreshes it.

## Versions

Each CLI release publishes the skill it embeds here, tagged with the CLI version. A tag therefore holds exactly the text that release of `builder` ships, and never describes a command that release does not have.

## Changes

The files are copied from upstream on every release, so a change made in this repository is overwritten by the next one. Report a problem with the skill in the [documentation repository](https://github.com/Project-Builder-Schematics/project-builder-docs/issues).
