---
name: generate-test
description: Use when creating or updating Course/Modules/*/test-*.adoc so a module gets a Dutch, requirements-based test assignment that builds one coherent mini-application using only concepts from the current and previous modules, with unambiguous functional and technical requirements.
argument-hint: Which module needs a test?
---

# generate-test

Create or update a module `test-*.adoc` chapter that describes one small application students must build independently, without step-by-step guidance and without room for interpretation.

## Scope

Use this skill for files under `Course/Modules/*/test-*.adoc`.

## File Naming

- The filename of a test always begins with the `test-` prefix.
- Follow the prefix with a short, lowercase, kebab-case slug that names the scenario, such as `test-bibliotheek.adoc` or `test-parkeergarage.adoc`.
- Never name a test file `labo.adoc`, `oefeningen.adoc`, or a numbered chapter name.
- If the module already contains one or more `test-*.adoc` files, pick a slug that does not collide with an existing file unless the user explicitly asks to update that test.

## Required Context

Before writing, read these sources:

- `AGENTS.md`
- `COURSE.md`
- the course authoring instructions that apply to `Course/**/*.adoc`
- the target module `00-objectives.adoc`
- the `00-objectives.adoc` of every previous module, to know the full allowed knowledge boundary
- the target `test-*.adoc` file if it already exists
- existing `test-*.adoc` chapters as style references when they exist; otherwise use existing `labo.adoc` chapters only as a reference for header, tone, and scenario size
- enough numbered chapters, labos, and tests from the target module and previous modules to confirm which concepts and APIs have already been taught and which kind of application students build
- the target module `labo.adoc` and `oefeningen.adoc` to avoid reusing the same scenario and to calibrate difficulty

## Core Goal

The test should:

- build one coherent mini-application
- describe **what** the application must do and, where needed, **which concept** students must use, but never give a step-by-step build plan
- contain only requirements that have exactly one reasonable interpretation
- assess the core concepts of the current module, combined with concepts from previous modules where useful
- only use concepts from the current module or previous modules
- be solvable independently by a student within a single test session
- read like a student-facing assignment, not like a tutorial or a solution dump

## Knowledge Boundary

- Allowed: concepts, syntax, and APIs taught in the current module or in any earlier module according to `COURSE.md`.
- Forbidden: anything introduced in a later module, even if it would make the solution simpler or more elegant.
- When in doubt whether a concept has been taught, search the numbered chapters of the current and previous modules. If you cannot find it, do not require it.
- The test must exercise the current module's core concepts; previous-module concepts are supporting material, not the main focus.

## Application Type and Test Goal

- Do not assume an application type. Derive it from the current and previous modules: look at which kind of project the numbered chapters, labos, and existing tests build, and which tools, frameworks, or project templates are used.
- Use the same application type that students worked with in the current module, unless the user asks otherwise.
- If the application type, the focus of the test, or the concepts the test must assess are unclear or ambiguous after investigating the modules, stop and ask the user what the goal of the test should be before writing anything.

## Unambiguous Requirements

A test must never contain requirements that are open to interpretation. Students must know exactly what is expected and which concept they must apply.

- Write every functional requirement as a concrete, verifiable outcome: name exact values, ranges, formats, messages, order, and edge cases where they matter.
- Avoid vague wording such as "op een gepaste manier", "correct", "duidelijk", "efficiënt", "gebruiksvriendelijk", or "zoals je wil".
- When a functional requirement can be implemented with more than one concept, and the choice matters for assessment, pair it with a technical requirement that states which concept students must use.
- When a functional requirement is fully unambiguous on its own, do not add a technical requirement just for the sake of it.
- Write a technical requirement as a short Dutch description of how to implement the requirement, for example: "Bewaar de ingegeven scores in een lijst en bereken het gemiddelde met een lus over die lijst."
- A technical requirement may name a concept, keyword, type, or API from the course inline, such as a loop, a method with a return value, or an exception type, but it must stay a description, not code.
- Keep each technical requirement attached to the functional requirement it clarifies, so students see both together.

## No Code Snippets

- Never include code snippets: no source code blocks, no code statements, no expressions, no method signatures, no class skeletons, and no starter code.
- Describe implementation expectations only in short prose, as technical requirements.
- Single identifiers or API names in backticks are allowed when they name a concept from the course, but never a combination that forms a code statement.
- Example input and output of the running application is not code and may be shown, as long as it contains no source code.

## Not a Step-by-Step Instruction

A test differs from a labo. Explicitly avoid:

- numbered build steps such as "Maak eerst ...", "Voeg daarna ... toe", "Pas nu ... aan"
- sections that each add the next implementation step
- `TIP` blocks or hints that reveal the solution beyond the technical requirements

Instead:

- describe the scenario and the expected behavior of the finished application
- express functional requirements as verifiable outcomes, such as "De applicatie toont ..." or "Wanneer de gebruiker ... ingeeft, ..."
- add technical requirements where a functional requirement alone leaves the choice of concept open
- group requirements by feature or responsibility, not by build order
- use example input and output to make expected behavior unambiguous

## Workflow

1. Confirm the target module and check which `test-*.adoc` files already exist in it.
2. If the user wants to update an existing test, update it in place. Otherwise create a new `test-<slug>.adoc` file in the module folder.
3. Read `COURSE.md` to determine the current module's position and which modules precede it.
4. Read the objectives of the current module and of all previous modules to build the list of allowed concepts.
5. Read nearby numbered chapters, labos, and tests to confirm terminology, the exact APIs that were taught, and the application type students work with.
6. If the application type or the goal of the test is still unclear, ask the user what the goal of the test should be and wait for the answer.
7. Choose one concrete scenario that naturally requires the current module's core concepts.
8. Reject any scenario that depends on concepts from later modules, or that duplicates the module labo or exercises.
9. Write the test using the standard chapter header and a short Dutch intro sentence below `=== Test`.
10. Structure the body as a specification of one finished application (see Required Chapter Shape).
11. Review every functional requirement for ambiguity and add a technical requirement wherever more than one interpretation or concept is possible.
12. Write all prose in Dutch using the `je` form.
13. Keep code identifiers and API names in English when you mention them.
14. Validate the chapter with a direct AsciiDoc render before finishing.

## Scenario Selection Rules

- Prefer a scenario that students can imagine quickly: game, simulator, calculator, checker, planner, ticket system, report generator, or small management tool.
- Make the scenario do real work with the module concepts instead of just naming them.
- Keep the scope small enough for a single test session and a single application.
- Use a different scenario than the module labo so students cannot copy their labo solution.

## Required Chapter Shape

Use this shape unless existing tests clearly establish a better variant:

1. Standard AsciiDoc header
2. Discrete module title
3. Discrete title `=== Test`
4. One short scenario sentence or paragraph
5. `'''`
6. `toc::[]`
7. `== Opdracht`: the scenario and the overall goal of the application
8. `== Vereisten`: requirements split into `===` subsections per feature; each functional requirement is a bullet, with its technical requirement as a nested bullet when needed
9. `== Voorbeeld`: example input and resulting output or behavior of the finished application, as a table, prose, or a literal block of program output, never source code
10. `== Algemene randvoorwaarden`: constraints that apply to the whole application, such as validation, error handling, or concepts that must be used throughout
11. Optional `== Bonus`: extra requirements for students who finish early, still within the knowledge boundary and equally unambiguous

## Quality Checks

Before finalizing, verify:

- the filename starts with `test-`
- the module title in the header matches the target module
- the application type matches what students built in the current module
- the prose is fully in Dutch and uses the `je` form consistently
- the test describes one coherent application instead of unrelated mini-tasks
- the test contains no step-by-step build instructions
- the test contains no code snippets of any kind
- every functional requirement has exactly one reasonable interpretation
- every requirement that leaves the choice of concept open is paired with a technical requirement
- every technical requirement is a short prose description, not code
- every required concept is taught in the current module or a previous module
- the current module's core concepts are clearly exercised
- the difficulty matches the module's position in the course
- the terminology matches the numbered chapters
- the scenario differs from the module labo and exercises
- the chapter contains no worked-out solution

## Repository-Specific Rule

Do not update the module `pdf.adoc` for a `test-*.adoc` change in this repository. The module PDF assemblies intentionally include only numbered chapter files and exclude non-numbered files such as `labo.adoc`, `extra.adoc`, `oefeningen.adoc`, and `test-*.adoc`.

## Validation

- Render the target `test-*.adoc` with `asciidoctor`.
- If you created or updated multiple tests, render each file to a distinct output path so the outputs do not overwrite each other.
- Fix any AsciiDoc parse errors before reporting completion.

## Minimal Output Pattern

```adoc
== Opdracht

Je maakt een applicatie voor <scenario>. De applicatie ...

== Vereisten

=== <eerste functionaliteit>

* De applicatie vraagt de gebruiker om een geheel getal tussen 1 en 10.
** Technisch: lees de ingave in als tekst en zet die om naar een geheel getal met een veilige conversie die geen exception gooit.
* Wanneer de ingave geen geheel getal is of buiten het bereik valt, toont de applicatie de melding "Ongeldige ingave" en vraagt ze opnieuw.
** Technisch: herhaal de vraag met een lus tot de ingave geldig is.

=== <tweede functionaliteit>

* De applicatie berekent het totaal van alle ingegeven getallen en toont dat als "Totaal: <waarde>".
** Technisch: schrijf een aparte methode die de getallen ontvangt en het totaal teruggeeft.

== Voorbeeld

|===
| Ingave | Resultaat

| 3, 5, 7
| Totaal: 15

| abc
| Ongeldige ingave
|===

== Algemene randvoorwaarden

* De applicatie mag bij geen enkele ingave crashen.

== Bonus

* Breid de applicatie uit zodat ...
** Technisch: ...
```

Adapt the wording to the application type students built in the current module. The example requirements above only illustrate the functional/technical pairing; replace them with requirements that fit the chosen scenario and module.
