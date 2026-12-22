# Contributing

Keep RepoContext a portable, Markdown-only Agent Skill. Preserve KISS, YAGNI,
DDD, and backward compatibility of repository pack schema v1 unless a documented
requirement justifies a breaking change.

Keep the shared skill repository-agnostic. Put project-specific paths, commands,
conventions and evidence rules in the target repository's `AGENTS.md` or
equivalent entrypoint, not in shared references. Installed copies of
`skills/repocontext/` update from this repository; do not edit copies by hand.
Keep the version in `plugin.json`, `.codex-plugin/plugin.json`, the CORE heading
and README consistent.

For a bug report, provide a minimal sanitized fixture or reproduction, exact
skill release, model and host, authorized tools, task wording, expected result,
actual result and relevant evidence. Do not upload secrets, proprietary source
or personal conversation transcripts.

For a change, identify the affected rule and acceptance criteria first. Keep
shared rules in `skills/repocontext/references/CORE.md` and workflow-specific
instructions in their respective references. Avoid duplicated contracts and
unnecessary mandatory steps. Keep all runtime skill references inside the skill
directory so standalone installation remains possible. Update README and
`evals/cases.md` only when affected. Check YAML frontmatter, JSON manifests,
relative links and unchanged schema compatibility. Run relevant behavioral
cases where possible; distinguish static checks from actual independent agent
runs, and report failures, missing tools and unverified behavior.

Do not claim benchmark wins or guaranteed token savings without reproducible
measurements. Submit small, focused changes and preserve existing attribution.

Use ASCII text, LF line endings, spaces for indentation, no trailing whitespace,
and a final newline. Format JSON with `jq --indent 4 .` and Markdown with
`mdformat` using GFM table and YAML frontmatter support. Preserve valid skill
frontmatter and check that formatting does not alter instruction semantics.
These are contributor conventions, not runtime dependencies.
