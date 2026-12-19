# Awesome-Document-Data-Modeling

# Awesome-Document-Data-Modeling

## Top Document Data Modeling Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Schema Design, ERD Visualization & Self-Hosted Modeling Tools*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Document Data Modeling**. These tools help teams design, visualize, and document database schemas—covering everything from document-oriented modeling for MongoDB and NoSQL databases to entity-relationship diagrams for relational systems, and the open-source DSLs and generators that keep models in version control.

**Examples** include MongoDB Data Modeling, Hackolade, Moon Modeler, DbSchema, SqlDBM, dbdiagram.io, and brModeloWeb (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted data modeling, open-source ERD generation, and community-driven schema design—ideal for teams seeking to avoid per-seat SaaS modeling fees and maintain full control over their data contracts. The open-source landscape is genuinely functional: **DBML** provides an open-source DSL for defining database schemas with CLI conversion to SQL [citation:2][citation:8], **brModeloWeb** is the only free and open-source tool offering conceptual-to-logical NoSQL aggregate modeling [citation:11], and **WizERD** generates ELK-layout ER diagrams from PostgreSQL dumps with zero overlap [citation:9].

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[SqlDBM](https://sqldbm.com/)** | Cloud-based SQL database modeling with browser-based ERD design and team collaboration. | Quote-based per user/seat (annual billing; contact sales for exact quote). | **No free forever tier**; demo/trial available upon request through sales. | ~$8.8M est. ARR (~$14M–$17M VC funding, ~40–55 employees) |
| **[dbdiagram.io](https://dbdiagram.io/)** | Free database visualizer built on DBML; 2.5M+ DBML docs created via dbdiagram.io and dbdocs.io. | **Personal Pro:** $8–$14/month ($96/year billed annually); **Team:** $75/month (3 editors). | **Free forever:** Up to 10 diagrams & doc projects, 1 editor, unlimited viewers, SQL import/export. | ~$4.6M–$5M est. ARR (Holistics; bootstrapped, ~37–70 employees) |
| **[Hackolade](https://hackolade.com/)** | Enterprise polyglot data modeling for MongoDB, Cosmos DB, Cassandra, Neo4j, and relational DBs (desktop only). | **Professional/Standard:** ~$200/month per dedicated seat (~$2,000/year). | **14-day free trial:** Full evaluation of all features, no credit card required. | Private / Undisclosed (bootstrapped, ~5 direct employees + external engineering) |
| **[DbSchema](https://dbschema.com/)** | Visual database designer with reverse-engineering and diagram generation for SQL and NoSQL (desktop only). | **Pro Personal:** $19.60/month or $196 one-time; **Pro Business:** $29.40/month or $294 one-time. | **Free forever Community Edition** (live DB diagrams & SQL editor, no saved design models) + **15-day Pro Trial** (all features). | Private / Undisclosed (Wise Coders GmbH; bootstrapped ISV, small core team) |
| **[Moon Modeler](https://www.datensen.com/)** | Desktop tool focused on document-oriented databases (MongoDB, Cosmos DB, Amazon DocumentDB) with aggregate design. | **Basic:** $99 one-time per user; **Professional:** $169 one-time per user (1 year of updates). | **14-day free trial:** No account/card required; PDF exports have a watermark and HTML reports are masked. | Private / Undisclosed (Datensen / Ideamerit s.r.o.; bootstrapped, ~2–5 employees) |

## Open-Source GitHub Projects

- **[DBML (Database Markup Language)](https://github.com/holistics/dbml)**  
  **The most widely adopted open-source DSL for database schema definition.** **Open-source DSL designed to define and document database schemas and structures**—simple, consistent, and highly-readable [citation:2][citation:8]. **Comes with a command-line tool and open-source JS library** to convert between DBML and SQL DDL [citation:2]. **Recommended best practice: have a `database.dbml` file in your root repository** [citation:8]. **Community-built parsers, editor plugins, and generators** extend the ecosystem [citation:8]. **Best for teams wanting a version-controlled, human-readable schema definition** that works with dbdiagram.io and dbdocs.io for visualization and documentation.

- **[brModeloWeb](https://github.com/rbsmello/brModeloWeb)**  
  **The only free and open-source tool with conceptual-to-logical NoSQL aggregate modeling.** **More than half a million registered users** from universities and professionals [citation:11]. **Adopts the classical database modeling methodology**—conceptual, logical, and physical design phases [citation:11]. **New NoSQL module** supports logical design based on the *aggregate* concept for document-oriented, column-oriented, and key-value models [citation:11]. **Semiautomatic EER converter** engages the designer in modeling decisions [citation:11]. **Comparison: brModeloWeb is the only tool in its class that is web-based, open source, and free**—Hackolade, Moon Modeler, and DbSchema are all proprietary and paid [citation:11]. **Best for teams wanting a free, open-source tool that covers conceptual-to-logical NoSQL modeling**—particularly educational and real-world design workflows.

- **[WizERD](https://github.com/Pork0594/WizERD)**  
  **The most CI-friendly open-source ERD generator with guaranteed zero overlap.** **Generates readable ER diagrams from PostgreSQL schema dumps** using the **ELK layout engine**—tables never render on top of each other, orthogonal edges with minimal crossings [citation:9]. **13 built-in themes**, flexible spacing (compact/standard/spacious), **column details with PK/FK/IDX/SEQ markers**, and support for tables, views, indexes, and sequences [citation:9]. **CI-friendly**—runs unattended in pipelines or scripts [citation:9]. **Best for teams wanting automated, readable ER diagrams from PostgreSQL dumps** without manual layout work.

- **[mcdview](https://pypi.org/project/mcdview/)**  
  **The most format-flexible open-source schema explorer.** **Turns a SQL data model into one self-contained HTML page** you can open, share, and explore—no server, no build step, no dependencies [citation:3]. **Eight input formats**: PostgreSQL and ~15 dialects via sqlglot, pgModeler `.dbm`, dbdiagram.io `.dbml`, Prisma, MySQL Workbench `.mwb`, Rails `db/schema.rb`, Mermaid erDiagram, Drizzle `schema.ts` [citation:3]. **Live database introspection** via `--db postgresql://...` [citation:3]. **Features**: overview grouped by schema, click a table to isolate it with neighbours, field detail (types, NOT NULL, DEFAULT, PK 🔑, clickable FK 🔗, indexes, comments), search, drag to rearrange, force-directed relayout, minimap, SVG export, `#schema.table` permalinks [citation:3]. **Tested on 13,408 real-world schemas and synthetic models to 5,000 tables with zero crashes** [citation:3]. **Best for teams wanting to explore any schema format in a single offline HTML file**—particularly useful for sharing models without a live database.

- **[DBerd](https://github.com/holydocs/dberd)**  
  **The most extensible open-source schema-to-diagram CLI.** **Go library and CLI** that extracts database schemas and generates diagrams [citation:6]. **Sources**: PostgreSQL, MySQL, CockroachDB, ClickHouse, **MongoDB** [citation:6]. **Targets**: D2, PlantUML, Mermaid, JSON [citation:6]. **Features**: `--skip-tables`, `--add-logical-references`, and **inferred relationship labelling** (`logical <source-column>`) for MongoDB collections [citation:6]. **Docker image available** [citation:6]. **Best for teams wanting a scriptable, extensible pipeline** from live databases to multiple diagram formats—especially for MongoDB schema extraction.

- **[mongo-erd-generator](https://www.npmjs.com/package/mongo-erd-generator)**  
  **The most zero-config open-source MongoDB ERD tool.** **CLI tool that reverse-engineers MongoDB databases** to create interactive ERDs [citation:14]. **Automatic relationship detection**—analyzes ObjectId references to infer 1:1, 1:Many, and Many:Many relations [citation:14]. **Deep inspection** detects field types, embedded documents, and junction tables [citation:14]. **Web-based viewer** with zoom, pan, and PNG export [citation:14]. **Zero config**—just connect and go [citation:14]. **Best for teams wanting instant MongoDB schema visualization** without defining a schema file first.

### Additional Strong Open-Source Options

- **dbml-atlas** (MIT) — **Turns DBML schemas into printable posters and interactive canvas explorers**—one command, no server, no account [citation:13]. **Interactive HTML viewer** with pan/zoom, full-text search, click-to-isolate tables, focus lines, minimap, dark mode, and deep links [citation:13]. **Printable SVG poster** with FK lines coloured by hub table [citation:13]. **Zero dependencies**—stdlib only [citation:13]. **Best for teams wanting a self-contained DBML viewer** that works from `file://` and regenerates in CI.

- **django-erd-generator** — **Generates ERDs and data dictionaries from Django models** in Mermaid, PlantUML, and dbdiagram formats [citation:7]. **Rich documentation** with field types, constraints, relationships, and help text [citation:7]. **CI/CD integration**—generate diagrams as part of onboarding and documentation automation [citation:7]. **Best for Django teams** wanting schema diagrams and data dictionaries from their models without manual drawing.

- **auto-db-diagram** — **Automates ERD generation from live databases** with headless and interactive modes [citation:10]. **MongoDB support** with configurable connection options and exhaustive document search [citation:10]. **Best for teams wanting automated diagram generation from MongoDB** without manual schema definition.

**Frameworks for building custom systems**: Choose **DBML** for a version-controlled schema DSL with dbdiagram.io visualization, **brModeloWeb** for conceptual-to-logical NoSQL aggregate modeling, and **WizERD** or **mcdview** for automated ERD generation from PostgreSQL. For MongoDB specifically, **mongo-erd-generator** or **DBerd** provide zero-config schema extraction.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Data modeling tools handle database schemas and potentially sensitive connection credentials; **never commit database passwords or connection strings** to version control alongside schema definitions.
- **Document data modeling and relational modeling are different disciplines.** **DBML is a schema DSL**, not a visual modeler—you write text and visualize it [citation:2][citation:8]. **brModeloWeb is the only open-source tool with conceptual-to-logical NoSQL aggregate modeling**—Hackolade, Moon Modeler, and DbSchema are all proprietary and paid [citation:11]. **WizERD is PostgreSQL-focused** with guaranteed zero overlap via ELK layout [citation:9]. **mcdview is a viewer, not an editor**—your schema file stays the source of truth [citation:3]. **mongo-erd-generator infers relationships from ObjectId references**—it does not validate or enforce schema rules [citation:14]. **Validate whether you need a schema DSL (DBML), a visual modeler (brModeloWeb), or an automated diagram generator (WizERD, mcdview)** before committing.

---

**Made for database architects, backend engineers, and teams building schema design infrastructure.**  
Let's make document data modeling more open, visual, and version-controlled.
