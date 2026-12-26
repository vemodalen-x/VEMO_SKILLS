# VEMO_SKILLS Quickstart

VEMO_SKILLS is a source-of-truth skill hub. Consumers pin the hub, regenerate
working skill copies, and use those skills through natural-language triggers.

## 1. Get the Hub

Use either a submodule or a normal clone.

```bash
git submodule add <repo-url> .governance/VEMO_SKILLS
git -C .governance/VEMO_SKILLS checkout v1.0.0
```

For a standalone clone:

```bash
git clone <repo-url> VEMO_SKILLS
cd VEMO_SKILLS
```

## 2. Inspect the Catalog

```bash
python3 bin/vemo-skills catalog
```
On Windows, use `python bin/vemo-skills ...` if `python3` is not installed.

Each line is a stable `<category>/<skill>` token activated by `skills/index.json` and backed by
`skills/<category>/<skill>/SKILL.md`.

## 3. Bind Skills into a Consumer Project

Start with one reviewed skill. The same source package works with both hosts.
From the hub root, preview the intended destination, then run the selected command without `--dry-run`:

```bash
python3 bin/vemo-skills bind --skill auditing-public-releases --dest ../consumer-project/.agents/skills --dry-run
python3 bin/vemo-skills bind --skill auditing-public-releases --dest ../consumer-project/.claude/skills --dry-run
```

Use the first destination for [Codex](https://learn.chatgpt.com/docs/build-skills), the second for
[Claude Code](https://code.claude.com/docs/en/skills). Repeat `--skill` for multiple exact names.
Omit it only for a full catalog. Binding copies each selected folder with metadata and references:

```text
skills/<category>/<name>/ -> .claude/skills/<name>/
```

Identical files are skipped. A differing package stops the bind before copying. Review and move the previous
package aside before retrying. Keep generated copies out of version control. If a run is interrupted,
re-run the same command and verify the selected packages.

Share only durable project constraints in `AGENTS.md`. [Claude Code's discovery rules](https://code.claude.com/docs/en/memory)
vary by version and surrounding instructions. Where needed, use a single `@AGENTS.md` import in
`CLAUDE.md` instead of duplicating policy. Do not install hooks, memory services or agents as a side effect of binding.

## 4. Verify the Hub

```bash
python3 bin/vemo-skills selfcheck
python3 bin/vemo-skills eval
```

The public release threshold is `9.5/10`. The eval command writes
`eval/out/report.json`.

## 5. Publish a Skill Change

Use the normal GitHub flow:

1. Edit or add the package under `skills/<category>/<name>/`; activate new packages in `skills/index.json`.
2. Generate and validate `agents/openai.yaml` for new packages.
3. Keep `README.md` and `README_zh.md` catalog rows in parity.
4. Update `CHANGELOG.md`.
5. Run `python3 bin/vemo-skills selfcheck` and `python3 bin/vemo-skills eval`.
6. Open a pull request.
