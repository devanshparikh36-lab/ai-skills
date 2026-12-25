# AI Skills

Open-source, reusable skills for AI assistants. Each skill is written once and
works in both **Claude** and **ChatGPT**.

## What is a skill?

A skill is a small folder that teaches an AI assistant how to do one job well.
The heart of it is a plain-text `SKILL.md` file containing:

- a short description of **when** the skill should be used, and
- step-by-step instructions for **how** the assistant should do the work.

Because a skill is plain Markdown, it is not tied to any one product. The same
file can be loaded as a skill, pasted into a project's instructions, or used as
the instructions for a custom assistant.

## Skills

| Skill | What it does |
|---|---|
| [stampduty](skills/stampduty/) | Works out Indian stamp duty, state by state, on mergers, demergers, slump sales and other corporate restructuring. A research aid, not legal advice. |

## Repository layout

```
skills/
  _template/        Starting point for a new skill
    SKILL.md
  stampduty/        Pan-India stamp duty analyser
    README.md
    SKILL.md
CONTRIBUTING.md     How to propose or improve a skill
LICENSE             MIT
```

## Using a skill

**In Claude**

1. Copy the skill's folder into your skills directory (for Claude Code this is
   `.claude/skills/` in a project, or `~/.claude/skills/` for all projects).
2. Start a new session. Claude picks the skill up automatically when a request
   matches its description.

**In ChatGPT**

1. Open the skill's `SKILL.md` and copy its contents.
2. Paste them into a Project's instructions or a custom GPT's instructions.
3. Start a chat in that Project or GPT.

Tools that read the `SKILL.md` folder format directly can use the folder as is.
Check your tool's documentation for where skill folders belong.

## Writing a new skill

1. Copy `skills/_template/` to `skills/<your-skill-name>/`.
2. Fill in the name, the description, and the instructions.
3. Test it on a few real requests in at least one assistant.
4. Open a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Contributing

Contributions are welcome: new skills, fixes to existing ones, and better
documentation. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## License

Released under the [MIT License](LICENSE). You may use, change, and share these
skills freely, including in commercial work.
