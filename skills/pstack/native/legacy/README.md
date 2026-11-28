# Retained upstream references

Upstream v0.15.48 (commit 9e278fe4d4ecd8bfe98b1b79bf4be662efb338cc) deleted the
prompt references of how, why and reflect and rewrote those skills as single-agent
text. The native how, why and reflect controllers still run their multi-child phases
and brief each child from those prompts, so the exact bytes shipped by upstream
v0.15.36 (commit c742dd61706fbacc1b95f1a20b7b988cf096ce6c, under
`pstack/skills/<skill>/references/`) are retained here, outside the pinned source
mirror. Original upstream authorship and MIT license remain; see the package NOTICE
and LICENSE. These are source-only references, not executable instructions for the
Cursor runtime.

- `how/`: `explorer-prompt.md`, `explainer-prompt.md`
- `why/`: `investigator-prompt.md`, `synthesizer-prompt.md`, `epistemics.md`,
  `source-playbook.md` and its `sources/` pages
- `reflect/`: `judgment-reviewer.md`, `tooling-reviewer.md`,
  `divergent-reviewer.md`, `synthesizer.md`

The files are byte-identical to that upstream commit except one line: the
example PR link in the What We Found template of `why/synthesizer-prompt.md` pointed
at the bare target `url` and now points at a GitHub pull URL, because the doctor
resolves every relative link in shipped native documents.

Do not edit these files to follow later upstream changes. Changing the native how,
why or reflect phase structure is a separate native decision. The interrogate
references have their own record in [interrogate/README.md](interrogate/README.md).
