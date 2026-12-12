# Contributing

Contributions to Mike Legal Skills are welcome. Keep changes focused,
portable, and easy to review.

## Skill Requirements

- Follow the repository structure documented in `README.md`.
- Keep the skill folder, frontmatter `name`, and slug of
  `metadata.mike-display-name` aligned.
- Use only string values in `metadata`.
- Use `mike-availability: "system"` only for skills approved to ship with
  Mike. New community skills should normally use `add-on`.
- Keep instructions lightweight and harness-neutral. Do not include CLI
  commands, named harness tools, or implementation-specific object models.
- Do not invent legal conclusions that are unsupported by the source material.
- Preserve stable skill and pack identifiers after publication.
- Store assistant skill document templates under `assets/` and reference
  each relative path in `SKILL.md`.

## Tabular Reviews

- Define columns in `table-columns.yaml` under the root `columns` key.
- Give every column a unique name, contiguous zero-based index, supported
  format, and non-empty prompt.
- Maintain shared instructions in
  `workflow-schema/tabular-review-instructions.md`, then regenerate every
  tabular skill:

```bash
python3 workflow-schema/generate-tabular-skills.py
```

Place skill-specific guidance in a separate heading after the generated
instruction block so regeneration preserves it.

## Validation

Run validation before opening a pull request:

```bash
python3 workflow-schema/validate-workflows.py
```

## Licensing and Provenance

By contributing, you confirm that you have the right to submit the material
under its stated license. Follow `PROVENANCE.md` for adapted or third-party
skills and `VERSIONING.md` when changing published skills.
