---
name: generate-labo
description: Use when creating or updating Course/Modules/*/labo.adoc so a module gets a Dutch step-by-step application exercise aligned with its objectives, nearby lessons, and existing labo style.
argument-hint: Which module needs a labo?
---

# generate-labo

Create or update a module `labo.adoc` chapter that guides students step by step through building one small application.

## Scope

Use this skill for files under `Course/Modules/*/labo.adoc`.

## Required Context

Before writing, read these sources:

- `AGENTS.md`
- `COURSE.md`
- the course authoring instructions that apply to `Course/**/*.adoc`
- the target module `00-objectives.adoc`
- the target module `labo.adoc` if it already exists
- at least two existing labo chapters as style references
- enough nearby numbered chapters from the target module to confirm which concepts and APIs have already been taught
- `oefeningen.adoc` when you need to avoid duplicating existing exercises or to calibrate difficulty

## Core Goal

The labo should:

- build one coherent mini-application
- grow step by step across 4 to 6 sections
- exercise the core concepts of the module
- stay within the module's current knowledge boundary
- read like a student-facing exercise, not like a solution dump

## Workflow

1. Confirm the target module and check whether `labo.adoc` already exists.
2. If the file is an empty placeholder, update it in place. If it does not exist, create `labo.adoc` in the module folder.
3. Read the module objectives and nearby numbered chapters to extract the main concepts the labo must exercise.
4. Read at least two existing labo chapters to mirror the current repo style, section granularity, and tone.
5. Determine the application type that fits the module context and neighboring chapters, such as console or WPF.
6. Choose one concrete scenario that naturally fits the module concepts.
7. Reject any scenario that depends on concepts from later modules.
8. Write or update the labo using the standard chapter header and a short Dutch intro sentence below `=== Labo`.
9. Structure the body as one progressive exercise:
   - section 1 introduces the scenario and basic setup
   - middle sections add the core mechanics one by one
   - final section gives extra challenges or extensions
10. Write instructions as actionable bullet points in Dutch using the `je` form.
11. Add `TIP`, `WARNING`, or `NOTE` blocks only when they clarify a likely pitfall or implementation hint.
12. Keep code identifiers and API names in English when you mention them.
13. Validate the chapter with a direct AsciiDoc render before finishing.

## Scenario Selection Rules

- Prefer a scenario that students can imagine quickly: game, simulator, calculator, checker, planner, ticket system, report generator, or small management tool.
- Make the scenario do real work with the module concepts instead of just naming them.
- Match the application type to the module context. Early modules will often use console apps; WPF modules should keep the labo in WPF.
- Keep the exercise small enough for a single chapter and a single application.

## Required Chapter Shape

Use this shape unless nearby labos clearly establish a better variant:

1. Standard AsciiDoc header
2. Discrete module title
3. Discrete title `=== Labo`
4. One short scenario sentence or paragraph
5. `'''`
6. `toc::[]`
7. Four to six numbered `==` sections
8. A final `== Extra`, `== Extra uitdagingen`, or similar extension section

## Quality Checks

Before finalizing, verify:

- the module title in the header matches the target module
- the labo matches the intended application type for the module
- the prose is fully in Dutch and uses the `je` form consistently
- the exercise builds one application step by step instead of unrelated mini-tasks
- each section adds a meaningful new requirement to the same application
- the requested concepts are all taught in the module already
- the difficulty matches the module's position in the course
- the terminology matches nearby chapters in the same module
- the chapter contains no full worked-out solution unless the user explicitly asks for one

## Repository-Specific Rule

Do not update the module `pdf.adoc` for a `labo.adoc` change in this repository. The module PDF assemblies intentionally include only numbered chapter files and exclude non-numbered files such as `labo.adoc`, `extra.adoc`, and `oefeningen.adoc`.

## Validation

- Render the target `labo.adoc` with `asciidoctor`.
- If you updated multiple modules, render each file to a distinct output path so the outputs do not overwrite each other.
- Fix any AsciiDoc parse errors before reporting completion.

## Minimal Output Pattern

```adoc
== 1. <scenario>

Kort introstuk.

* Maak een nieuwe console-applicatie.
* Vraag de gebruiker om ...
* Declareer variabelen voor ...

== 2. <eerste mechaniek>

* Voeg logica toe voor ...
* Toon het resultaat van ...

== Extra uitdagingen

* Voeg een extra regel toe.
* Breid de toepassing uit met ...
```

Replace `console-applicatie` in the scaffold with the module-appropriate application type when the module is not console-based.