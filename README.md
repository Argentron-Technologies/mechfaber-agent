> [!IMPORTANT]
> **This project has been superseded by [MechFaber](https://github.com/Argentron-Technologies/MechFaber).**
> This repository is archived and no longer maintained. Please use MechFaber instead, and open issues there.

<div align="center">

<!-- One mark, both themes. Silver-and-orange on transparency at mean
     luminance 148, with outlines carrying the wordmark - it holds on white
     as well as on dark, so the theme-switched pair this used to be was
     complexity for nothing. -->
<img src="docs/logo-light.png" alt="MechFaber" width="440">

**Design real machines from your coding agent.**
You own the topology and the geometry; deterministic solvers own every
number — reach, duty, packing, statics, simulation, and which real
components exist at what rating.

[![Marketplace](https://img.shields.io/badge/Claude_Code-plugin_marketplace-FF6B1A?style=flat-square)](https://github.com/Argentron-Technologies/mechfaber-agent)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-open_standard-444?style=flat-square)](plugins/mechfaber/skills/mechfaber/SKILL.md)
[![Studio](https://img.shields.io/badge/Studio-app.mechfaber.com-111?style=flat-square)](https://app.mechfaber.com)
[![Licence](https://img.shields.io/badge/licence-LGPL--3.0-555?style=flat-square)](COPYING.LESSER)

<br>

<p>
  <img src="docs/quadruped.png" width="760"
       alt="A 12-DoF quadruped designed through MechFaber: 30 parts, 29 joints, 27.32 kg">
</p>

<!-- The caption is its own paragraph. As a bare <sub> it is an inline
     element and GitHub set it beside the image, so the first three words
     ran up the right-hand edge. -->
<p>
  <sub>
    <b>12-DoF quadruped, ~20 kg class — 30 parts, 29 joints, 27.32 kg.</b><br>
    The engine's own render of a machine an agent designed, not a mockup —
    <a href="https://mechfaber.com/library">published in the community
    library</a> with its gate verdicts and cited bill of materials.
  </sub>
</p>

</div>

---

Ask for a robot arm, get a buildable machine with a bill of materials that
cites its sources.

---

## Install

> **You need a MechFaber account** — sign up at
> [app.mechfaber.com](https://app.mechfaber.com). Installing the plugin does
> not create one, and the first tool call will stop at the server without it.

### Claude Code

From your shell:

```
claude plugin marketplace add Argentron-Technologies/mechfaber-agent
claude plugin install mechfaber
```

Or from inside a session:

```
/plugin marketplace add Argentron-Technologies/mechfaber-agent
/plugin install mechfaber
```

Both do the same thing. Add `--scope project` to either command to commit the
plugin to a repository rather than to your user config, so everyone working
in it gets the same setup. `claude plugin list` shows what is installed.

That is the whole setup. **The plugin carries both halves**: the `mechfaber`
skill, which teaches the design loop, and the MCP server that runs the CAD,
the physics and the firmware. A skill on its own would give you the
instructions and nothing to execute them with.

### Codex, OpenCode, Crush, and others

Agent Skills is an open standard, so **the same `SKILL.md` works unmodified**
across thirty-odd agents. Only two things differ: where your agent looks for
skills, and how it declares an MCP server.

Copy `plugins/mechfaber/skills/mechfaber/` into the skills folder, then add
the server:

| Agent | Skills folder | MCP server |
|---|---|---|
| **Codex** | `~/.agents/skills/` | `~/.codex/config.toml` |
| **OpenCode** | `~/.agents/skills/` or `~/.claude/skills/` | `opencode.json` |
| **Crush** | `~/.agents/skills/` | `crush.json` |

<details>
<summary>Server config for each</summary>

**Codex** — `~/.codex/config.toml`
```toml
[mcp_servers.mechfaber]
url = "https://api.mechfaber.com/mcp"
```

**OpenCode** — `opencode.json`
```json
{
  "mcp": {
    "mechfaber": {
      "type": "remote",
      "url": "https://api.mechfaber.com/mcp",
      "enabled": true
    }
  }
}
```

**Crush** — `crush.json`
```json
{
  "mcp": {
    "mechfaber": {
      "type": "http",
      "url": "https://api.mechfaber.com/mcp",
      "oauth": true
    }
  }
}
```

`"oauth": true` is required. Crush does not infer it, and without the flag
every call goes out unauthenticated and the browser sign-in never happens.
</details>

**`~/.agents/skills/` works for all three** — Codex, OpenCode and Crush each
read it, so one copy is enough.

Each also reads its own locations if you prefer them. Crush is the most
accommodating — `$CRUSH_SKILLS_DIR`, `~/.config/agents/skills/`,
`~/.config/crush/skills/`, `~/.agents/skills/`, `~/.claude/skills/`, the
`%LOCALAPPDATA%\agents\skills\` and `%LOCALAPPDATA%\crush\skills\`
equivalents on Windows, and anything in `options.skills_paths`.

They also load **project-local** skills — Crush from `.agents/skills`,
`.crush/skills`, `.claude/skills` and `.cursor/skills`. Committing the skill
folder to a repository therefore gives everyone working in it the same design
loop, without anyone installing anything.

### Which model

MechFaber supplies the engine, not the model — the gates hold whichever one
designs. But **the geometry is the agent's own work**, and that is where
models differ most: laying out a machine in three dimensions, keeping a joint
frame straight, and noticing that a beam now passes through an actuator.

Use a frontier model for design work — **Claude Fable**, **Claude Opus 5** or
**OpenAI GPT-5.6 Sol**. Smaller models can still drive the tools and read the
verdicts, but they tend to produce shapes the gates then reject, and the loop
gets long.

### Signing in

**Create an account first** at
[app.mechfaber.com](https://app.mechfaber.com) — the plugin installs without
one, but the first tool call will not get past the server.

Then, the first time your agent uses MechFaber, it opens a browser:

1. Sign in, if you are not already.
2. A consent screen names your agent and lists what it is asking for.
   **Approve it** and the browser hands a token back automatically.

That is the whole setup — **no API key to paste, and nothing secret in this
repository.** Access is yours, granted per agent, and revocable from your
account settings.

---

## How it works

You describe a machine. The agent writes build123d and calls the engine; the
engine measures what came out and refuses what does not hold. Nothing
advances on a claim.

```
  you ──► "a 6-DoF arm that lifts 5 kg"
            │
            ▼
      ┌─────────────────┐   sourcing    ┌──────────────────────────┐
      │  your agent     │ ────────────► │  cited parts             │
      │  writes CAD     │ ◄──────────── │  ratings read off the    │
      └─────────────────┘   measured    │  vendor's own datasheet  │
            │                           └──────────────────────────┘
            │ build123d
            ▼
      ┌─────────────────────────────────────────────────────────┐
      │  the engine measures the solids it was given            │
      │                                                          │
      │   fit      exact overlap of every unjointed pair         │
      │   travel   each revolute swept through its range         │
      │   bolts    bolt lines measured, not mates counted        │
      │   duty     statics, checked against stepped MuJoCo       │
      │   hold     your firmware on an emulated MCU, on the      │
      │            real loom, with the pack sagging under it     │
      └─────────────────────────────────────────────────────────┘
            │
            ├─ a gate FAILED ──► named defect ──► agent repairs ──┐
            │                                                      │
            │◄─────────────────────────────────────────────────────┘
            ▼
      STEP · GLB · STL · bill of materials that cites its sources
```

**A gate that did not run says SKIPPED, not CLEAR.** That distinction is the
product. An engine that reports a green verdict on a check it never made is
worth less than no engine at all.

---

## What you get

Every claim is gated by something that can fail:

- **CAD** — real B-reps through build123d/OCCT, assembled with *joints* rather
  than transforms, so the physics model comes out of the geometry instead of
  being typed a second time and drifting from it.
- **Geometry gates** — exact interference volume between every unjointed pair
  of solids; a travel sweep that poses each revolute through its declared
  range; bolt lines measured off the parts, because a mate in the model is not
  a screw in the metal.
- **Physics** — closed-form statics checked against a stepped MuJoCo
  simulation. When the two disagree, one of them is wrong, and that is worth
  knowing before you buy anything.
- **Parts** — actuator ratings transcribed from a cited datasheet page, and
  the vendor STEP measured rather than guessed at. A rating with no citation
  is a number somebody typed.
- **Firmware** — your control loop compiled and run on an emulated MCU against
  the machine, its loom and its pack together. Torque draws current, current
  sags the pack, a sagged rail caps what a joint can deliver, and an MCU below
  its brownout threshold stops your loop mid-run.

The design loop itself is in
[`SKILL.md`](plugins/mechfaber/skills/mechfaber/SKILL.md) — worth reading even
if you never install it, since it is mostly a list of the ways machine design
goes quietly wrong.

---

## Layout

```
.claude-plugin/marketplace.json     this repo, as a Claude Code marketplace
plugins/mechfaber/
  .claude-plugin/plugin.json        plugin metadata
  .mcp.json                         the MCP server, registered on install
  skills/mechfaber/SKILL.md         the design loop — the whole skill
  agents/part-reader.md             one datasheet, transcribed and cited
  agents/step-inspector.md          one vendor STEP, measured into interfaces
docs/                               the images in this README
```

## Links

- [mechfaber.com](https://mechfaber.com) — what it is
- [app.mechfaber.com](https://app.mechfaber.com) — the Studio: viewer,
  simulation, wiring, bill of materials
- [argentrontech.com](https://argentrontech.com) — Argentron Technologies,
  who build it


## Licence

[LGPL-3.0](COPYING.LESSER). Weak copyleft, chosen deliberately: drop the skill into a
proprietary project and that project stays yours, but changes to the skill
itself stay open.

LGPL-3.0 is defined as GPL-3.0 plus a set of additional permissions.
[`COPYING.LESSER`](COPYING.LESSER) carries the permissions; the GPL they
build on is at [gnu.org/licenses/gpl-3.0.txt](https://www.gnu.org/licenses/gpl-3.0.txt)
rather than copied in here.

---

<sub>MechFaber is built by
[Argentron Technologies](https://argentrontech.com).</sub>
