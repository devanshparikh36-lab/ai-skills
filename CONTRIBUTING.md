# Contributing

Thank you for helping improve this collection. Everyone is welcome to
contribute, whether that is a new skill, a fix, or clearer documentation.

## Ways to contribute

- **Propose a skill.** Open an issue describing the job the skill would do and
  who it is for.
- **Add a skill.** Copy `skills/_template/`, fill it in, and open a pull request.
- **Improve a skill.** Fix unclear steps, add a missing edge case, or tighten
  the description so the skill triggers at the right time.
- **Report a problem.** Open an issue with the request you made, what the
  assistant did, and what you expected.

## Rules for a good skill

1. **One job per skill.** If the description needs the word "and" twice, split
   it into two skills.
2. **Say when to use it.** The description should name the situations and
   phrases that should trigger the skill.
3. **Write for both assistants.** Use plain instructions. Avoid features that
   exist in only one product unless you mark them as optional.
4. **No private data.** Do not include client names, personal details,
   passwords, API keys, or confidential material in a skill or its examples.
5. **Only share what you may share.** Submit your own work, or work whose
   license allows it to be released under MIT.

## Pull request checklist

- [ ] The skill lives in its own folder under `skills/`.
- [ ] `SKILL.md` has a `name` and a `description` at the top.
- [ ] You tested the skill on at least three real requests.
- [ ] The examples contain no private or confidential information.

## License

By contributing, you agree that your contribution is released under the
[MIT License](LICENSE).
