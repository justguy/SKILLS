# SKILLS

A collection of reusable, self-contained AI agent skills.

## Available skills

| Skill | Description |
| --- | --- |
| [Critical Thinking](critical-thinking/) | Review a draft before it's final: task-specific checklists, code-checked numbers and quotes, confidence kept within the evidence, and an honest note on what wasn't verified. |
| [Skynet](skynet/) | Opt-in comic robot villain persona, with adjustable sarcasm, theatrical evil, and an absurd superiority complex. |

## Using a skill

Each skill lives in its own directory and includes a `SKILL.md` with YAML front matter and instructions. Copy the entire skill directory into a compatible agent's skills location or load its instructions manually. Installation and discovery vary by host. No particular host integration is required by Skynet.

## Adding skills

Create a new lowercase, hyphenated directory at the repository root. Include a `SKILL.md` with a matching name and a concise description, usage instructions, dependencies (if any), and boundaries. Include examples and verification cases where useful. Keep credentials, private data, and proprietary material out of commits.

## Licensing

This repository is licensed under the [MIT License](LICENSE). Third-party names and trademarks remain subject to their respective owners' rights.
