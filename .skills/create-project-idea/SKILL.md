---
name: create-project-idea
description: Create a new project idea document for this repository, written in Brazilian Portuguese (canonical) and translated to English, following the structure of the matching category. Use whenever the user wants to add, write, draft, document or propose an idea, concept or proposal (game, game mechanic, law or public policy, non-profit initiative, service, or a brand-new category), even if they do not mention the repository, categories or "skill".
---

# Create Project Idea

Turn a user's idea into a bilingual document that matches the repository's conventions.

## How categories work

Categories are the top-level folders of the repository. Never assume a fixed list.
Everything specific to a category lives in that folder's `CATEGORY.md`:

```
---
description: one line saying what belongs in this category
reference: path/to/an/example/README.pt-BR.md      # optional
variants:                                           # optional
  name: path/to/example/README.pt-BR.md
---
Optional: required structure, extra rules.
```

A new category is just a new folder (see `references/category-template.md`). This skill needs no edits.

## Workflow

1. **Discover categories.** List top-level folders (ignore hidden ones and non-category folders). Read each `CATEGORY.md` frontmatter `description`. If a folder has no `CATEGORY.md`, infer its purpose from the README category table.
2. **Select one category** from the user's idea. Do not write anything yet.
   - Two plausible matches: ask which one.
   - No match: say so and offer to create a new category.
3. **Read that category's full `CATEGORY.md`.** If it defines `variants`, use the one the user named; if none was named, ask. Never guess.
4. **Load the reference document.** Use `reference` (or the variant's path). If missing or not found, use the most complete existing `README.pt-BR.md` in the category. If the category is empty, follow `CATEGORY.md` alone. Use the reference for structure and depth only; never copy its subject or wording.
5. **Check you have enough.** If essential information is missing, ask before writing. Do not invent details.
6. **Write the Portuguese document** (`README.pt-BR.md`). Use the structure from `CATEGORY.md`, or the default below when it defines none.
7. **Translate the whole document to English** (`README.md`) in the same pass; see Translation.
8. **Validate** (see checklist), then **deliver**.

## Default structure

Used when `CATEGORY.md` defines none:

`# Título` → `## Descrição` → `## Funcionamento` → `## Aplicações` → `## Referências`

Subsections, lists, tables and a concrete usage example are welcome when they clarify the idea. Match the reference's Markdown conventions.

## Optional section: implementations

`## Implementações` (`## Implementations` in English) lists projects that implement the idea. It is always the last section, in any category.

- Include it only when the user provides a real repository. Otherwise omit it, even if the reference document has it.
- One line per project: `- [Name](repository URL), por [user](profile URL): main technologies.` In English, use `by`.

## Writing rules (all categories)

- Write in Brazilian Portuguese.
- Explain the problem, who benefits and how the idea works.
- Separate what exists today from future possibilities. Describe proposals as proposals.
- Do not invent products, companies, laws, studies, statistics, URLs or sources. List a reference only if you know it is real. If unsure, leave it out or flag it for verification.
- No unsupported metrics or claims that something is already validated.
- Category rules in `CATEGORY.md` add to these and win on conflict.

## Translation

Translate every translatable word, nothing more. Keep headings, order, lists, tables, links, images, blockquotes and formatting identical. Do not translate URLs, file paths, code, identifiers or technical tokens. No summarizing, improving, notes or introductions.

## Validate

- Both documents exist and are complete.
- The section structure matches the category and the English mirrors the Portuguese 1:1.
- No copied wording from the reference.
- Every reference or legal/factual claim is verifiable or flagged.

## Deliver

Show both documents for review, with the category, the variant if any, the reference used, and a proposed location:
`<category>/<kebab-case-english-slug>/README.pt-BR.md` and `README.md`.

Write files only when the user asks you to save them. Never commit. When you create a **new category**, also add its row to the category table in both READMEs, using its `description`.
