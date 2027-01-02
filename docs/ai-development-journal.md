# AI Development Journal

Use this journal to make AI-assisted development visible and reproducible.

For each substantial AI-assisted change, record:

- the goal and relevant context provided to the tool
- the suggestions or code produced
- what you accepted, changed, or rejected
- tests and other verification performed
- limitations, risks, or follow-up work

## 2026-11-18: Documentation templates

- **Goal and context:** Expand the starter's brief documentation prompts into
  simple SRS and architecture templates so students can focus on requirements
  quality and architectural reasoning during the holiday-week milestone.
- **AI assistance:** Codex proposed and drafted structured Markdown sections,
  requirement and decision tables, traceability prompts, and editable Mermaid
  diagrams. It also linked the templates from the README.
- **Review decisions:** The existing `docs/requirements.md` and
  `docs/architecture.md` locations were retained as the single, obvious places
  for evolving project documentation. The templates use optional prompts and
  stable identifiers without prescribing a student project's features or
  schema. No new documentation tooling or dependency was added.
- **Verification:** Markdown structure, internal links, placeholder consistency,
  whitespace, and Python source compilation were checked. The existing test
  suite was also attempted, but `pytest` was not installed in the available
  environment.
- **Limitations and follow-up:** Each team must replace the example content,
  remove sections that do not apply, keep requirements measurable, and update
  architecture decisions and traceability as implementation evolves.

## 2026-11-19: SQLAlchemy database foundation

- **Goal and context:** Introduce the SQLAlchemy 2.x ORM in Module 2 without
  implementing project-specific tables or taking design decisions away from
  students.
- **AI assistance:** Codex replaced the direct SQLite connection helper with an
  engine, session factory, declarative base, request-scoped session dependency,
  and SQLite foreign-key event. It also added a Pydantic schemas package,
  database configuration tests, and supporting course documentation.
- **Review decisions:** The foreign-key listener is scoped to the application
  engine, and the session dependency has an explicit generator type. Alembic,
  database drivers, sample entities, and CRUD operations were intentionally not
  added.
- **Verification:** All three tests passed, including checks that SQLite
  foreign-key enforcement is active and the database dependency yields a
  SQLAlchemy session. Python source compilation and `git diff --check` also
  passed. The test run reported one third-party Starlette deprecation warning
  on the local Python 3.14 environment.
- **Limitations and follow-up:** Students must create and explain their own ORM
  entities, relationships, constraints, validation schemas, and persistence
  behavior. The starter does not yet provide schema migrations.


## Week 2 Journal Entry
  Continuing my quest tracker, I asked Codex to review my requirements file. At this point, I set some functional requirements for my project; I want to create a quest tracker prototype showing complete and ongoing quests. Upon asking Codex to review the requirements files, I noticed it kept track of the amount of functional requirements. Not only that, it also analyzes their quality. There was some ambiguity for some of them. I was balancing technicality and simplicity, so I wasn’t sure how to describe, for example, adding a quest. After rewriting my functiional requirements, I decide to ask Codex to review them again. It turns out, it tracks my improvements as well. It even provides some revision recommendations. Then, when I reviewed ‘architecture.md’, I asked Codex about the overall goal. Initially, it felt redundant because it sounded like it’s talking about the entire project again. Then, upon scrolling down. I found the breakdown for the file. When I asked about architecture goals, it provided excerpts I can write down. I was worried that writing those prompts down counts as copying, so I’m trying to write something similar. Perhaps I should ask Codex to review the files and explain the purpose before working on it. Another lesson I should consider is just asking Codex about a section so that I can narrow my scope down.

  ## Week 3 Journal Entry
  I decided to refer to Codex when determining where to implement my program. According to Codex, I have to create my own files within the app folder. For my main logic, Codex suggests I implement within my created file, "quest_service.py" Codex defining the purpose of each file helps me prioritize.

