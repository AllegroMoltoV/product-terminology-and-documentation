# Product Terminology and Documentation

[![a11v lab](https://a11v.dev/badge.svg)](https://a11v.dev/team-habits)

Keep documentation aligned with the product and use the same customer-facing terms across screens, errors and help.

## Install in a project

Download this repository or clone it. Copy each skill folder from [skills/](skills/) to the corresponding directory in your project. Keep the folder names intact. Check for existing folders before copying. Start a new session in the project.

| Skill | Codex | Claude Code |
| --- | --- | --- |
| [current-state-docs](skills/current-state-docs/SKILL.md) | `.agents/skills/current-state-docs/` | `.claude/skills/current-state-docs/` |
| [glossary-and-actors](skills/glossary-and-actors/SKILL.md) | `.agents/skills/glossary-and-actors/` | `.claude/skills/glossary-and-actors/` |

Local installation works without an Agensi account. Leave the `agensi/` directory out of your local skills directory.

## Try it

> The glossary maps the internal name tenant to workspace. The product exports CSV only, but the guide still promises XML. Draft the export button and replace the outdated sentence. Show the changes without editing files.

The button uses workspace and the guide describes CSV exports. The glossary remains the single definition of the term. Any useful history belongs in the change log.

## Access

Read the glossary, relevant screens and current behavior. Limit edits to the requested text. Renaming a label does not grant permission to rename database fields.

## Use through Agensi

Open [Product Terminology and Documentation on Agensi](https://www.agensi.io/skills/product-terminology-and-documentation). With Agensi connected, ask your agent to run `start-here` from `product-terminology-and-documentation` for this project. Review the proposed changes to project instructions.

## Move from Team Habits

The original Team Habits listing has been retired. Choose the skills to move. For Agensi, request a partial migration with this pack's `start-here`. For a direct install, verify the selected local skills in a fresh session instead. After verification, remove only the corresponding unchanged calls to the retired listing. Review custom rules separately. Keep local instructions and other selections intact. Report remaining retired calls, including any independent plan review without a replacement.

## Rebuild the Agensi package

The `main` branch is the source for this pack. From the repository root, run the following code with Python 3. It reads committed bytes directly from Git so local line endings do not affect the package. The archive includes the [Agensi setup instructions](agensi/start-here.md) under their distribution path. The script prints the source commit and refuses to overwrite an existing archive.

```python
from subprocess import check_output
from zipfile import ZipFile

commit = check_output(["git", "rev-parse", "main"], text=True).strip()
files = {
    "LICENSE": "LICENSE.txt",
    "skills/current-state-docs/SKILL.md": "skills/current-state-docs/SKILL.md",
    "skills/glossary-and-actors/SKILL.md": "skills/glossary-and-actors/SKILL.md",
    "agensi/start-here.md": "skills/start-here/SKILL.md",
}
with ZipFile(f"language-{commit[:12]}.zip", "x") as archive:
    for source, target in files.items():
        data = check_output(["git", "show", f"{commit}:{source}"])
        archive.writestr(target, data)
print(commit)
```

Compare the extracted paths and SHA-256 digests with the intended release before submitting. Keep the ZIP outside version control.

## License

[MIT](LICENSE)

---

<img src="https://raw.githubusercontent.com/AllegroMoltoV/a11v-dev/main/site/assets/logo-on-light.svg#gh-light-mode-only" alt="a11v lab" width="120"><img src="https://raw.githubusercontent.com/AllegroMoltoV/a11v-dev/main/site/assets/logo-on-dark.svg#gh-dark-mode-only" alt="a11v lab" width="120">

by [a11v lab](https://a11v.dev/team-habits).

a11v lab のロゴは、このリポジトリのライセンスの対象外です。 / The a11v lab logo is not covered by this repository's license.
