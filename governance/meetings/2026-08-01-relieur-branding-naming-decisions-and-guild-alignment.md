# Meeting Notes: 2026-08-01 — Relieur: Naming and Branding Alignment for the Document Extraction Engine

## Metadata
* **Date**: August 1, 2026
* **Participants**: `@gpineda` (Lead Architect & Systems Engineer), `@Antigravity` (AI Coding Assistant)
* **Status**: Decided, Documented, and Integrated
* **Location / Repository**: `github.com/ouvrage-systems/.github`

---

## 1. Context: Rejecting Corporate Jargon for Organic Guild Branding

In this session, we reviewed the architectural branding and nomenclature of the project previously known as `ouvrage-doc-etl-py` (slated for a complete rewrite in Go). The corporate, Silicon Valley-style moniker "Doc-ETL" was rejected as it broke the cohesive bilingual naming convention that defines the **Ouvrage** constellation.

### The Personal & Cultural DNA of Ouvrage Naming
The project's naming scheme reflects the personal journey of its creator:
* **The French Academic Path**: Preparatory classes (CPGE MPSI/MP, province, 2015–2016) and engineering studies at **INSA Centre Val de Loire (STI, promo 2020)**. This foundation anchors the project's semantic, geometric, and literary components in the French language.
* **The German Industrial Connection**: Internships and professional engagement in **Konstanz, Germany** (at the German-Swiss border). This anchor dictates that the low-level, technical, systems-oriented components utilize Germanic terminology.

Thus, the naming matrix is strictly divided:
1. **German for systems, concurrency, and core runtimes**: `Strom` (stream/electricityVM), `Pegel` (gauge/trace concurrency), `Kern` (shared compiler core library).
2. **French for user-facing, domain-specific, and structural concepts**: `Calque` (tracing paper/template compiler), `Carton` (cardboard/schema blueprints), `Lutrin` (lectern/static asset host).

### The Reductive nature of "Doc-ETL" vs. the Structural Depth of "Relieur"
At first glance, `Doc-ETL` appears more technically explicit: it directly references the Extract, Transform, and Load paradigm. However, we chose to replace it with `Relieur` (Bookbinder) for two critical reasons:
* **Reductiveness of the ETL Moniker**: In modern software, "ETL" is clinically corporate. It evokes database-to-database flat table migrations. It fails to convey the **physical layout parsing, geometric token merging, and semantic structural reconstruction** that our engine actually performs.
* **The Metaphorical Accuracy of the Bookbinder**: The *relieur* takes loose, unorganized, and disparate paper sheets (representing raw PDFs, HTML, DOCX, or RFC text files), organizes their margins and layout, and binds them into a single, cohesive, and structured book (representing the unified Pandoc AST / Markdown). The bookbinder is not just a conveyor (like ETL); they are a **synthesizer of structure**.

"Doc-ETL" felt like an intruder—a piece of corporate jargon in an otherwise organic, artisan guild of tools. By choosing `Relieur`, we elevate the project from a generic database script to an industrial-grade, sovereign compiler of documents.

---

## 2. The Naming Journey: Analysis and Rejection of Candidates

We conducted a rigorous first-principles critique of various naming proposals, evaluating their pronunciation, semantic accuracy, and visual branding potential:

### A. The Germanic Path (Systems Focus)
We explored single-syllable German words to match the technical weight of `Strom` and `Pegel`:
* **`Satz`** (typeset/sentence/theorem):
  * *Rationale*: Highly polysemic in German—representing typesetting (*Schriftsatz*), a sentence (*Satz*), and a logical proposition (*Satz*).
  * *Rejection*: Deemed too austere, rigid, and cold for a CLI tool (`osatz`). It fractured the warmer, tactile relationship established by user-facing French tools.
* **`Riss`** (draft/outline/blueprint):
  * *Rationale*: Represents the technical elevation drawing or layout trace (*Aufriss*).
  * *Rejection*: Too abstract and architectural.

### B. The Latin Path (Monastic Scriptorium Focus)
We examined Latin terms to evoke the medieval copyist monks:
* **`Scriptorium`** (scribe workshop) & **`Scripto`** (alias):
  * *Rationale*: Represented the transcription factory.
  * *Rejection*: *Scriptorium* was too long. *Scripto* was rejected because it sounded like *Scribus* or student-journalist software used to write cheap press articles, losing the noble systems aura.
* **`Rubrica`** (red headings/annotations):
  * *Rationale*: The *rubricator* was the scribe who structured raw copyist text with red headings.
  * *Rejection*: Felt too academic or research-oriented ("outil de chercheur").
* **`Antiquaire`** (*Antiquarius* - master copyist):
  * *Rationale*: The monastic copyists of ancient texts.
  * *Rejection*: Ruined by the modern French meaning (antique dealer).

### C. The Mechanical & Physical Tools Path
We explored the physical tools of the scribe and printer:
* **`Plume`** (quill) & **`Encre`** (ink):
  * *Rationale*: The mediums of writing.
  * *Rejection*: They represent writing *ex-nihilo*. They left the false impression of graphic design/vector tools (like Inkscape) rather than document ingestion and compilation.
* **`Crible`** (sieve):
  * *Rationale*: The tool used to sift grains, representing filtering noise from documents.
  * *Rejection*: Pronunciation in English was too awkward and sounded like "crime."
* **`Rogneuse`** (edge trimmer/paper cutter):
  * *Rationale*: Trimming margins and headers.
  * *Rejection*: Sounded too brutal, like a chainsaw ("tronçonneuse") or a heavy construction tool.
* **`Palimpseste`** (scraped parchment):
  * *Rationale*: Highly praised. The manuscript is scraped of physical noise (headers, margins) to write clean text over it.
  * *Rejection*: Too long and complex to type dynamically in the CLI (`opalimpseste`). It was kept as a candidate for the underlying document transformation process rather than the tool's name itself.

---

## 3. The Selection: Ouvrage-Relieur (`orelieur`)

We officially selected **`Ouvrage-Relieur`** (`ouvrage-relieur-go` - CLI: `orelieur`) as the project name.

```text
  [ Raw PDF/HTML/DOCX ] ──► [ orelieur (Ingests & processes) ] ──► [ Pandoc AST / Markdown ]
                                       │
                                       ▼ (The Relieur Metaphor)
                  Takes loose, unstructured sheets of paper,
                  sorts them, and binds them into a cohesive book.
```

### The Metaphor of the Bookbinder
The bookbinder (*relieur*) is the craftsman who takes loose, separate sheets of paper (regardless of their format, content, or origin), organizes them, sews them together, and binds them into a single, cohesive, and structured book.
* **Input-Agnosticism**: Just as a bookbinder does not care if the paper contains poetry or engineering tables, `Relieur` ingests raw PDF, DOCX, HTML, or TXT (RFCs) without caring about the source format.
* **Compilation to AST**: The process of sewing and binding represents compiling unstructured physical text blocks into a structured, semantic **Pandoc AST**.
* **Branding & CLI**: `orelieur` is short, elegant, and carries a distinct French prestige. Its visual identity revolves around the physical crafts of thread, leather, and bound paper, matching the tactile aesthetic of `Calque` and `Lutrin`.

---

## 4. Architectural Symbiosis: Relieur vs. Codex

During the naming process, we clarified the relationship between `Relieur` and `Codex` (`ouvrage-hw-hid-codex`):
1. **`Relieur`** is **the Compiler** (the tool). It takes raw, unstructured documents, scrapes layout noise, and binds them into clean, structured Markdown / YAML.
2. **`Codex`** is **the Registry** (the library of specs). It takes the outputs of `Relieur` and compiles them into a structured database of hardware specs (e.g., USB-IF HID Usages) written in KCL.
3. **`Lutrin`** is **the Presenter** (the S3 static host). It holds the Codex open, serving the generated static pages and code modules to the network.

### The "Slow Software" Philosophy Validation
This naming session took place on the whiteboard, prioritizing conceptual maturation over hasty coding. In systems engineering, naming is not superficial; it enforces **conceptual stability**. 

By spending this session refining the metaphors and boundaries of `Relieur`, `Codex`, and `Lutrin`, we ensure that the Go codebase we are about to build will remain stable, modular, and require near-zero maintenance in the future.

---
*Meeting recorded by `@Antigravity` in partnership with `@gpineda`*
