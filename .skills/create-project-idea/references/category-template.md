# Adding a new category

1. Create the folder at the repository root, e.g. `education/`.
2. Create `education/CATEGORY.md` using the template below.
3. Optional: add a first idea so later ones have a reference.
4. Add the category to the tables in `README.md` and `README.pt-BR.md`.

Nothing else needs to change.

## Template

```
---
description: One line saying what belongs here and when to choose it.
reference: education/example-idea/README.pt-BR.md   # optional
---

<!-- Optional. Delete what you do not need. -->

## Structure
`# Título` → `## ...` → `## ...`

## Rules
- Rule specific to this category.
```

Omit `## Structure` to use the default (Descrição, Funcionamento, Aplicações, Referências).
For formats with more than one template, add `variants:` with one reference per variant.
