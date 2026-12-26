# llm-link rules

The rules the llm-link library follows to read coding agents on a Mac: where each agent keeps its files, what its
fields are called, the wording of its screens and the models it takes.

- `v1/rules.json` is the readable copy.
- `v1/rules.signed.json` is what apps fetch. They follow it only if its signature matches a key built into them, it
  is sound, and its serial is higher than the rules they already have.

The rules are data. They can't name a program to run, a command line, a key to press or anything sent to an agent.

Changes here are signed by the maintainer, so pull requests can't be merged as they are. Open an issue if an agent
has changed and is being read wrongly.
