# Tasteful UI 3.1

**English** · [中文](README.zh-CN.md) · [Install](#install) · [Examples](docs/README.md) · [Skill](tasteful-ui/SKILL.md)

A frontend design skill for Codex and Claude Code. Give it a working screen, a design brief, or two screenshots. It helps the agent decide what deserves attention, what to keep, and which change is worth shipping.

<table>
  <tr><th width="50%">Direct</th><th width="50%">With Tasteful UI 3.1</th></tr>
  <tr>
    <td><a href="docs/examples/cinema-direct.jpg"><img src="docs/examples/cinema-direct.jpg" alt="Soft Focus cinema with three landscape posters on a black background"></a></td>
    <td><a href="docs/examples/cinema-skill.jpg"><img src="docs/examples/cinema-skill.jpg" alt="Soft Focus cinema with illustrated film titles, a staircase, an eye and a black cat"></a></td>
  </tr>
</table>

**Soft Focus cinema.** Both versions start with the same brief. The illustrated titles give each film a distinct identity. The direct version makes showtimes easier to scan. [Phone](docs/examples/cinema-phone.jpg) · [Saved screenings](docs/examples/cinema-active.jpg)

## Install

Copy the `tasteful-ui` folder into your agent's skills directory. For an upgrade, move the previous copy outside that directory first.

```sh
git clone https://github.com/DonkeyKing01/tasteful-ui-skill.git
cd tasteful-ui-skill
mkdir -p ~/.codex/skills
cp -R tasteful-ui ~/.codex/skills/
```

For Claude Code, use `~/.claude/skills/` as the destination. On Windows, run these PowerShell commands from the repository root.

```powershell
New-Item -ItemType Directory -Force "$HOME/.codex/skills" | Out-Null
Copy-Item -Recurse -LiteralPath ./tasteful-ui -Destination "$HOME/.codex/skills/"
```

## Try it

Use `$tasteful-ui` in Codex or `/tasteful-ui` in Claude Code.

```text
$tasteful-ui Redesign this project list. Keep the filters and shortcuts. Check the longest real title on a phone.

$tasteful-ui Review these two screenshots without editing files. Which looks better? Which would you ship? Pick one change that matters.
```

## What changed in 3.1

- **Keep the strongest part of the first draft.** Try an alternative when a specific layout decision is uncertain. When the direction is clear, spend that time on the hardest interaction.
- **Follow the content.** Check the crop that gives an image meaning, the values someone needs to compare, or the action that belongs beside a decision.
- **Review the result in use.** When a browser is available, inspect desktop and phone layouts, perform the main action and come back. Report what improved and what became harder.

The [core instructions](tasteful-ui/SKILL.md) work on their own. The agent can consult [composition exercises](tasteful-ui/references/art-direction.md) or [68 visual studies](tasteful-ui/references/catalog.md) for a specific design question.

## A second example

<table>
  <tr><th width="50%">Direct</th><th width="50%">With Tasteful UI 3.1</th></tr>
  <tr>
    <td><a href="docs/examples/bakery-direct.jpg"><img src="docs/examples/bakery-direct.jpg" alt="Bakery menu with product cards and an order summary"></a></td>
    <td><a href="docs/examples/bakery-skill.jpg"><img src="docs/examples/bakery-skill.jpg" alt="Bakery menu with a yellow shop sign, four illustrated loaves and a sold-out stamp"></a></td>
  </tr>
</table>

**Huilong Bakery.** The yellow sign, hand-drawn bread and sold-out stamp share a visual style. On a phone the customer can check the quantity, pickup time and total together. [Phone](docs/examples/bakery-phone.jpg) · [After selecting two items](docs/examples/bakery-active.jpg)

Both pairs are selected GPT-6.3 Astra examples. Each run created its own copy and artwork. [Original briefs and earlier examples](docs/README.md)

## Credits

The reference library draws inspiration from [awesome-design-md](https://github.com/VoltAgent/awesome-design-md). Earlier versions drew on [Google DESIGN.md](https://github.com/google-labs-code/design.md), [21st.dev](https://21st.dev/) and [Refactoring UI](https://www.refactoringui.com/).

[MIT license](LICENSE)
