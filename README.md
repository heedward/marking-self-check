# Marking self-check

A worksheet, a worked example and an agent skill for one question: **does the marking on
your AI-generated content survive until people see it, and can you show what you rely on?**

It is for companies that offer generative AI features (images, audio, video or text),
including features built on another company's model. It checks an AI output feature
against Article 50(2) of the EU AI Act, with Article 50(5) on how the information reaches
people, using Section 1 of the Code of Practice on Transparency of AI-Generated Content
(10 Jun 2026) as the checklist; the Commission's guidelines C(2026) 7702 final (5 Nov
2026) are cited where they explain how Article 50 applies.

*It records what was checked and what the tools returned. It is not legal advice and not a
legal finding. Heedward does not certify and does not perform conformity assessment.*

*Drafted with an AI agent. Checked by Heedward's founders on 1 December 2026.*

## What is here

| Path | What it is |
|---|---|
| [`worksheet/worksheet.md`](worksheet/worksheet.md) | The worksheet. One copy per output feature. It starts with the result, then covers scope, the marks on your output and who applies them, whether they survive your pipeline, how people can check where the content came from, and each of the 12 measures of the code of practice that are not optional, as met, gap, not checked or not applicable |
| [`worksheet/example-spike.md`](worksheet/example-spike.md) | A worked example, filled in with our own test of four image generators through five sharing routes (November 2026) |
| [`skills/marking-self-check/`](skills/marking-self-check/SKILL.md) | An agent skill that has your coding agent fill in the worksheet from your codebase |
| `.claude-plugin/`, `plugin.json`, `.agents/plugins/` | Plugin manifests, so that Claude, Codex and other agents can install the skill as a plugin |

There is no software of ours in the package. For the checks it points to open-source
tools: `c2pa-check`, `c2patool` and `markproof`.

## Three ways to use it

**1. With an agent that reads skills.** The skill is a folder with a `SKILL.md` in the
open Agent Skills format. Install it as a plugin, or copy the folder.

- *Claude Code:* in a session, run
  `/plugin install heedward-marking-self-check --marketplace heedward/marking-self-check`.
  The skill then runs as `heedward-marking-self-check:marking-self-check`.
- *claude.ai and Cowork:* on the Plugins page, add the GitHub repository
  `heedward/marking-self-check` as a marketplace, then install the plugin from it.
- *Codex:* run `codex plugin marketplace add heedward/marking-self-check`, then install
  the plugin from the Plugins Directory.
- *Many agents at once* (Cursor, GitHub Copilot, Gemini CLI, Cline, Windsurf and others):
  `npx skills add heedward/marking-self-check`, with the open-source `skills` command-line
  tool. That tool sends anonymous usage data unless you set `DISABLE_TELEMETRY=1`.

Or copy the folder yourself:

- *In one project, for Claude Code and Cline:* copy `skills/marking-self-check/` to
  `.claude/skills/` in the project. Both read it from there.
- *Claude Code, all projects:* copy it to `~/.claude/skills/`. If an earlier version is
  there, replace it: Claude Code uses your own copy before a project's.
- *Cline, all projects:* copy it to `~/.agents/skills/` or `~/.cline/skills/`; it then
  shows under Customize → Skills → Installed. Cline also reads a project's
  `.clinerules/skills/`, `.cline/skills/` and `.agents/skills/`. (Checked on Cline 4.1.27.)
  In our test with a local model, Cline listed the skill but did not offer it to the model;
  if the skill does not load, use way 2 below.
- *Other agents that read `SKILL.md`:* put the folder where your agent looks for skills;
  `.agents/skills/` is a common choice.

Then ask in plain words, for example: *"Does the image we generate keep its C2PA when a
user downloads it? Document it for Article 50."* The agent should load the skill by
itself.

**2. With any other agent.** Tell it: *"Read `skills/marking-self-check/SKILL.md` and
follow it for our [feature]."* The file is plain instructions.

**3. Without an agent.** Copy `worksheet/worksheet.md` and fill it in by hand. The worked
example shows what a filled-in sheet looks like.

## Set-up for the checks

The skill fills in the worksheet from your code without any tool. The checks on your output samples need `c2pa-check`. These are in section 3 of the sheet and test whether marks survive your pipeline. Without `c2pa-check`, the agent uses `c2patool` if you have it, or records the check as not run.

The skill never installs a tool itself. You install each tool once, as below. The C2PA checks run offline, and nothing in the skill uploads your files.

### `c2pa-check`

`c2pa-check` is open source (MIT or Apache-2.0) and made by c2pa.design. The skill is tested on version 0.6.3, [published on 9 Nov 2026 as a GitHub release](https://github.com/c2pa-design/c2pa-check/releases/tag/v0.6.3). Each archive holds one file, the `c2pa-check` program.

The SHA-256 checksums below are the ones in the release's SHA256SUMS file. We checked the macOS Apple silicon one ourselves on 4 Dec 2026.

| Platform | File | SHA-256 |
|---|---|---|
| macOS, Apple silicon | `c2pa-check-aarch64-apple-darwin.tar.gz` | `ffb279e04f02fc4c5934248281f0cc4441e599f28712d3681514d4b60c7528c7` |
| macOS, Intel | `c2pa-check-x86_64-apple-darwin.tar.gz` | `ef24d416121160274b15329e33429f908fb333f83e04ce0bd3b0038716b0848f` |
| Linux, ARM | `c2pa-check-aarch64-unknown-linux-musl.tar.gz` | `6ce1a02e6e9c227293683b583f4198441a700778396dd9edcaef5253e863ca15` |
| Linux, x86-64 | `c2pa-check-x86_64-unknown-linux-musl.tar.gz` | `a8f8b235f91a58aab869272609492b6b2f883e055c2aef9fd8983c6f88ba1fac` |
| Windows, x86-64 | `c2pa-check-x86_64-pc-windows-msvc.zip` | `b7538ffc537017696921ecfb3048a53f195d827b6c7f1375fc70acbda2ba48d9` |

On macOS and Linux, run the commands below. On Linux, use `sha256sum` in place of `shasum -a 256`.

```bash
F=c2pa-check-aarch64-apple-darwin.tar.gz   # your platform's file, from the table
curl -LO "https://github.com/c2pa-design/c2pa-check/releases/download/v0.6.3/$F"
shasum -a 256 "$F"                         # must match the table; if not, stop
tar xzf "$F"                               # gives one file, c2pa-check
mv c2pa-check /usr/local/bin/              # or any folder on your PATH
c2pa-check --version                       # 0.6.3
```

On Windows, download the zip and check it against the table with `certutil -hashfile <file> SHA256`. Then unzip it and put the program on your PATH.

### `markproof` (optional)

`markproof` checks what a running endpoint returns. It is open source (Apache-2.0): [github.com/Tippel-AI/markproof](https://github.com/Tippel-AI/markproof). It had no release as of 24 Nov 2026, so we pin it to a commit; the commit hash fixes the exact source. It needs Python 3.11 or later and goes in its own virtual environment:

```bash
python3 -m venv ~/.markproof
~/.markproof/bin/pip install "git+https://github.com/Tippel-AI/markproof@2966ded11e5ff8f69742ec9cc1e8a47fb0133741"
export PATH="$HOME/.markproof/bin:$PATH"   # add to your shell profile, so the agent finds markproof
```

## Which models

On 24 Nov 2026 we ran an earlier draft of the skill twice in Claude Code with Claude: it loaded by itself and wrote the sheet without changing code. On 30 Nov 2026 we ran version 0.2 four times in Claude Code with Claude Opus 5.5, on the text-summary feature of an open-source note-taking app, from its code only, with no output samples. The last run used the text published here; the earlier three used drafts of it. In every run, the only file it wrote was the sheet. With no output samples, these runs could not check whether marks survive the pipeline (section 3 of the sheet); for images, the worked example shows that part with our own test.

With a small local model in Cline (five tries), it did not produce a sheet you could rely on. With too little context, the task drifted when Cline compacted it. With enough context and an explicit prompt, it filled in the form, but invented a commit hash, named the wrong company as the provider and decided the scope itself. It changed no code.

Use a capable model, and check every line an agent drafted before you rely on the sheet.

## What the skill does, and does not do

It reads your code, runs open-source checks on your machine, and writes one file in your
project: your copy of the worksheet. Tool output goes to a temporary folder. Every line it drafts is marked **[agent]** until you confirm it.

It does not:

- upload your files, code or outputs to any service itself. A vendor's online watermark
  detector is explained, and you decide whether to use it. Your agent still sends what it
  reads to its own model provider, as it does for any task; use a local model if that
  matters;
- change your code or settings, or add, remove or alter marks;
- decide whether the law applies to you, or tell you that you comply. Unclear questions
  are marked *for counsel*.

## A second pair of eyes

If you want an outside view of a filled-in sheet, send it to us, with anything
confidential removed. We will review it free of charge, tell you what we would check next,
and ask what the form is missing. Our review is not an audit, a certification, an assurance
or legal advice; please do not cite it as a Heedward review of your compliance. Send it to hello@heedward.com. How we handle what you send is on our privacy page,
heedward.com/privacy.

## Licence

- **The agent skill** (`skills/`) and the plugin manifests are under the MIT licence, in `LICENSE`. The skill keeps its own copy of the worksheet inside `skills/`, so that copy comes with the skill, under MIT.
- **The worksheet and the worked example** (`worksheet/`) and this README are under CC BY 4.0, in `LICENSE-CC-BY-4.0.md`. You may share and adapt them for any purpose, including commercially, if you give appropriate credit to "Heedward", link to the licence and say whether you changed them.

## Keeping it current

The worksheet and the skill carry the date and the versions of the texts they were written
against. The skill keeps its own copy of the worksheet in
`skills/marking-self-check/references/worksheet.md`, so it works when installed on its own;
the two copies are kept the same.

*Heedward, Sofia. Version 0.2, 30 November 2026.*
