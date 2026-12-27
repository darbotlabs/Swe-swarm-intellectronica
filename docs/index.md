# Repository guide

This repository is a catalog of agent skills and the generated Claude plugin marketplace that distributes them. The guide documents the checked-in repository at revision `9092e0bdb4d94d851204af643ff879d61c7eb98d` and labels interpretation separately from facts extracted from source.

> **Preview format:** this project has no native documentation renderer or repository-level web stack. This Markdown file is the primary source; `docs/index.html` is an intentionally static, dependency-free fallback preview.

## Quick start

To install a single skill with the workflow advertised by the root catalog:

```bash
npx skills add intellectronica/agent-skills --skill skill-name
```

To install the complete marketplace and then one of its plugins through Claude Code or Cowork:

```bash
claude plugin marketplace add intellectronica/agent-skills
claude plugin install skill-name@intellectronica-skills
```

Replace `skill-name` with a name from the catalog in the root `README.md` or the `skills/` directory. These commands are extracted from the existing `README.md`; they require the corresponding external CLI and are not implemented by this repository.

## Repository setup

The repository itself has no root dependency manifest, application server, or generated-site build. A fresh checkout is sufficient for browsing the skills. The two repository-maintenance scripts require Python 3.12 and PyYAML:

```bash
python -m pip install pyyaml
python .github/scripts/generate-plugins.py
python .github/scripts/update-readme.py
```

The Python version and dependency match `.github/workflows/generate-plugins.yml` and `.github/workflows/update-readme.yml`. Run the scripts from the repository root because they use repository-relative paths.

Individual skills can have their own runtime and credentials. Read that skill's `SKILL.md` before running any bundled helper. For example:

- `skills/beautiful-mermaid/SKILL.md` documents Bun, `npx tsx`, or Deno invocation options.
- `skills/gpt-image-1-5/SKILL.md` and its `scripts/generate_image.py` document Python/`uv` usage and an OpenAI credential.
- `skills/upstash-redis-kv/SKILL.md` and its `scripts/upstash-client.ts` document Bun usage and Upstash credentials.

## Architecture

### Source and generated distributions

```text
skills/<skill>/
  SKILL.md                 canonical skill metadata and instructions
  references/              optional supporting material
  scripts/                 optional executable helpers
          |
          | .github/scripts/generate-plugins.py
          v
plugins/<skill>/
  README.md                generated install summary
  .claude-plugin/plugin.json
  skills/                  copied skill instructions and references
  scripts/                 copied helper scripts, when present

.claude-plugin/marketplace.json
                            generated marketplace index
```

**Extracted fact:** `.github/scripts/generate-plugins.py` clears and rebuilds `plugins/`, copies each source skill, creates plugin manifests and READMEs, and creates the marketplace manifest. Its trigger is a push to `main` that changes `skills/**`.

**Extracted fact:** `.github/scripts/update-readme.py` reads the `skills/*/SKILL.md` YAML frontmatter and rewrites the catalog between the first and last `---` lines in the root `README.md`. Its workflow runs on every push to `main`.

**Inferred contributor rule:** edit `skills/` and run the generators instead of treating `plugins/` as hand-authored source. This follows directly from the generated warning in each plugin README and the generator's destructive rebuild behavior, but it is not enforced by a separate repository policy file.

### Skill contract

A discoverable skill has a directory in `skills/` containing `SKILL.md`. The script extracts YAML frontmatter fields `name` and `description`; the rest of the file contains the agent instructions. A skill may also contain:

- `references/` for supporting documentation;
- `scripts/` or other helper files copied into the generated plugin;
- `SKILL.md` examples, prerequisites, and workflows.

There is no single project API. The main user-facing surface is the skill catalog and each skill's documented external CLI, REST API, or helper workflow. Consult the selected skill rather than assuming repository-wide endpoints or interfaces.

## Configuration

There is no centralized runtime configuration. Configuration is skill-specific and is documented close to each implementation:

- credentials are generally supplied through environment variables or explicit helper-script arguments;
- endpoint selection and external service behavior belong to individual skills;
- `.claude-plugin/marketplace.json` and `plugins/*/.claude-plugin/plugin.json` are generated distribution metadata;
- root automation configuration is stored in `.github/workflows/`.

Do not commit credentials. A skill that requires a token should obtain it through its documented environment variable or authenticated CLI, not through repository files.

## Maintenance workflows

### Add or update a skill

1. Create or update `skills/<skill>/SKILL.md`.
2. Add optional `references/` and `scripts/` content under the same skill.
3. Keep valid YAML frontmatter with at least `name` and `description`.
4. Run `.github/scripts/generate-plugins.py`.
5. Run `.github/scripts/update-readme.py`.
6. Review changes in `skills/`, `plugins/`, `.claude-plugin/marketplace.json`, and `README.md`.

The generation workflow assigns a plugin version from the Unix timestamp of the latest Git commit that modified the source skill. New or uncommitted skill paths can therefore fall back to the current time.

### Validate the repository

No tests, lint task, package manifest, or repository-wide check workflow is present in the inspected revision. The available validation is generation-based:

```bash
python .github/scripts/generate-plugins.py
python .github/scripts/update-readme.py
git diff --check
git status --short
```

After regeneration, inspect `git diff` and verify that generated content reflects the intended source changes. Validate a bundled helper separately according to its skill instructions; its dependencies and credentials are not part of a repository-wide environment.

## Troubleshooting

### The generator cannot import `yaml`

Install the workflow dependency:

```bash
python -m pip install pyyaml
```

### A generated plugin or catalog entry did not change

The scripts expect a `skills/<skill>/SKILL.md` with YAML frontmatter. Confirm that `name` and `description` are present and run both scripts from the repository root.

### Plugin generation has unexpected timestamps

Plugin versions come from Git history for each skill. In a shallow or history-free checkout, `generate-plugins.py` may not find the intended commit and uses the current time. Fetch the needed history before regenerating versioned artifacts when reproducible timestamps matter.

### A helper command fails

Read the skill's own `SKILL.md` and references first. The repository intentionally has no common dependency install or runtime command: Python, TypeScript, Bun, Deno, and external CLIs are selected by individual skills, and some helpers require service-specific credentials.

### The root README or plugin files appear to be overwritten

Both the root catalog and `plugins/` are generator outputs. Preserve changes in the corresponding `skills/` source where possible, regenerate, and review the resulting diff rather than editing generated files alone.

## Evidence register

| Claim type | Claim | Evidence in this repository |
| --- | --- | --- |
| Extracted fact | The catalog supports `npx skills` and Claude marketplace installation commands. | `README.md` installation section |
| Extracted fact | `skills/*/SKILL.md` is the source used to enumerate skills and descriptions. | `.github/scripts/update-readme.py`, `.github/scripts/generate-plugins.py` |
| Extracted fact | Plugin output and the marketplace manifest are generated from `skills/`. | `.github/scripts/generate-plugins.py` |
| Extracted fact | Plugin generation requires Python 3.12 and PyYAML in automation. | `.github/workflows/generate-plugins.yml` |
| Extracted fact | README regeneration requires Python 3.12 and PyYAML in automation. | `.github/workflows/update-readme.yml` |
| Extracted fact | The project has no native docs renderer or root dependency manifest. | repository inventory at revision `9092e0bdb4d94d851204af643ff879d61c7eb98d` |
| Extracted fact | The root license is CC0 1.0, while generated plugin manifests currently declare MIT. | `LICENSE.txt`, `.github/scripts/generate-plugins.py`, `plugins/*/.claude-plugin/plugin.json` |
| Extracted fact | The repository notice describes DarbotLabs research material, while marketplace and README metadata identify the intellectronica catalog. | `NOTICE.md`, `.claude-plugin/marketplace.json`, `README.md` |
| Inference | Source changes should be made in `skills/` and distributed files regenerated. | destructive behavior in `.github/scripts/generate-plugins.py` and auto-generated notices in `plugins/*/README.md` |

The license and naming evidence is intentionally recorded rather than silently reconciled: changing ownership, licensing, or publication identity needs project-owner authorization.

## Publication and privacy

No Pages workflow or docs deployment action exists in the inspected revision. The checked-in `docs/index.html` can be opened locally, but this change does not enable Pages, change repository visibility, or publish private content. A Pages preview should only be refreshed through an existing authorized toolbox action if one is configured by the hosting environment.
