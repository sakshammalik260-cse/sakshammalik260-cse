<p align="center">
  <img src="assets/beamline.svg" width="760" alt="SM monogram between two branching data flows">
</p>

<h1 align="center">Saksham Malik</h1>

<h3 align="center">Engineer. Developer. Builder.</h3>

<p align="center">
  <strong>Apache Beam contributor</strong> working on data processing, backend systems, and software reliability.<br>
  B.Tech in Computer Science and Engineering (Data Science) · Class of 2030<br>
  JAIN (Deemed-to-be University) · Bengaluru, India
</p>

<p align="center">
  <a href="https://github.com/sakshammalik260-cse">GitHub</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/saksham-cse/">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/sakshammalik260-cse/Saksham-portfolio">Portfolio source</a>
</p>

<p align="center"><em>Build with curiosity. Engineer with precision.</em></p>

## About me

I’m a computer science undergraduate working on reliable software for distributed systems. In Apache Beam’s Java and Python SDKs, I trace failures through a large production codebase, isolate the root cause, and write regression tests that reproduce the bug before I fix it.

One bug I investigated started with a shared dictionary. A vector search handler changed an input record’s metadata in place, so another branch of the pipeline could see the wrong values. That kind of interaction shapes how I design and test the backend services I build.

## Open-source contributions

### [Apache Beam](https://github.com/apache/beam) · Apache Software Foundation

**Merged changes**

| Contribution | Engineering impact |
| --- | --- |
| **SpannerIO metadata**<br>Java · Cloud Spanner<br>[#41880](https://github.com/apache/beam/pull/41880) · Merged | Change streams can store metadata in a separate Google Cloud project. Existing pipelines still default to the source project. |
| **DataFrame variance**<br>Python · Numerical correctness<br>[#42055](https://github.com/apache/beam/pull/42055) · Merged | Constant positive or negative infinity now yields `NaN` for variance. The zero-variance shortcut still applies to finite constants. |
| **Vector search**<br>Python · BigQuery and Milvus<br>[#41990](https://github.com/apache/beam/pull/41990) · Merged | Both enrichment handlers now copy metadata, preserving the original input across pipeline branches. |

**Active proposals**

| Proposed change | PR |
| --- | --- |
| **Python · DataFrames**<br>Align `corrwith()` results with their column names. Regression tests exercise different Python hash seeds to catch ordering errors. | [#42632](https://github.com/apache/beam/pull/42632)<br>Open |
| **Python · Data quality**<br>Add a schema-aware `Expect` transform with declarative rules, structured violation records, and per-rule metrics. | [#41845](https://github.com/apache/beam/pull/41845)<br>Open |
| **Java · Delta IO**<br>Align Hadoop dependencies within the Delta IO module for compatibility with newer Java runtimes. | [#42292](https://github.com/apache/beam/pull/42292)<br>Draft |

[Full Apache Beam pull request history](https://github.com/apache/beam/pulls?q=is%3Apr+author%3Asakshammalik260-cse) · Statuses checked on 30 December 2026

## Professional experience

**Software Development Engineering Intern · PygenicArc**<br>
November 2026 – Present

## Featured projects

### [LockIn](https://github.com/sakshammalik260-cse/LockIn) · In development

I’m building a learning platform for engineering students. The backend models skill prerequisites, assessment evidence, and study plans using synthetic data. Personalized roadmaps and live AI assistance are planned for the student-facing product.

`Next.js` · `TypeScript` · `Python` · `FastAPI` · `PostgreSQL` · `SQLAlchemy` · `Alembic` · `Docker`

### [RebootX AI](https://github.com/sakshammalik260-cse/Rebootx-ai) · In development

A self-hosted service for recovering failed automations. Temporal coordinates safety checks, retries, and outcome verification. A transactional outbox queues work alongside incident records. Recovery runs in simulation by default, with partial support for live n8n retries.

`Python` · `FastAPI` · `Temporal` · `PostgreSQL` · `React` · `TypeScript` · `n8n`

### [Smart RF Scan Scheduler](https://github.com/sakshammalik260-cse/smart-rf-scan-scheduler) · Research prototype

A scheduler that chooses which frequency band to scan next. A trained random forest estimates activity from past observations, and a revisit rule limits how long a band can go unscanned. The repository includes a frozen inference package and a simulated receiver for experiments on synthetic HDF5 data.

`Python` · `scikit-learn` · `NumPy` · `Pandas` · `h5py` · `FastAPI` · `React`

### [VERITAS AI](https://github.com/sakshammalik260-cse/ANVATION-HELL-FIRE-) · MVP

A contract review tool that compares PDF clauses with a policy playbook. It retrieves relevant rules using local embeddings, generates findings with Gemini, and checks the cited evidence against the extracted text.

`Python` · `FastAPI` · `PyMuPDF` · `Ollama` · `Gemini` · `React`

### [Saksham Portfolio](https://github.com/sakshammalik260-cse/Saksham-portfolio) · Local build

An interactive portfolio that morphs a particle portrait as the reader scrolls. On supported mobile browsers, a worker renders the portrait with OffscreenCanvas to keep the main thread responsive. A static image serves as a fallback.

`Next.js` · `TypeScript` · `Three.js` · `WebGL` · `OffscreenCanvas`

## Technical stack

| Area | Tools and techniques I use |
| --- | --- |
| Languages | ![Python](assets/python.svg) · Java, JavaScript, TypeScript, SQL, Bash |
| Backend | ![FastAPI](assets/fastapi.svg) · REST APIs, SQLAlchemy, Alembic |
| Data engineering | Apache Beam, Pandas, NumPy, PostgreSQL |
| Frontend | ![React](assets/react.svg) · Next.js, HTML, CSS |
| Infrastructure and tools | ![Docker](assets/docker.svg) · Linux, WSL2, Git, GitHub, VS Code |
| AI and machine learning | scikit-learn, OpenCV, Hugging Face |
| Testing and quality | pytest, unit tests, regression tests, debugging, static analysis |

**Currently exploring** · Distributed systems, streaming architectures, Apache Kafka, Apache Flink, Kubernetes, AWS, and system design.

## Achievements and hackathons

- **Google Fund My Crazy 2026** · National rank 19 with [CityPatch](https://github.com/sakshammalik260-cse/citypatch), a civic infrastructure concept for reporting and managing urban issues.
- **Smart India Hackathon 2026** · Selected in the university’s internal round.
- **ANVATION 2026** · Built VERITAS AI for contract review.
- **e-Yantra Innovation Challenge** at IIT Bombay and **IndustrySolve** · Participant.
- **INCEPTRIX 2027** · Developing LockIn for the upcoming event.

## Current engineering focus

- **Open source** · Investigating how Beam handles column alignment, invalid records, and dependency compatibility across SDKs.
- **Backend engineering** · Building LockIn’s planning workflows and testing how changes in assessment evidence affect skill estimates.
- **Computer science fundamentals** · Practicing data structures and algorithms in Java and studying how distributed systems handle ordering and failure.

## GitHub activity

In December 2026, I merged [LockIn’s project recommendation workflow](https://github.com/sakshammalik260-cse/LockIn/pull/46) and [GitHub integration](https://github.com/sakshammalik260-cse/LockIn/pull/50). Both run against synthetic data during development.

[Contribution calendar](https://github.com/sakshammalik260-cse) · [All pull requests](https://github.com/pulls?q=is%3Apr+author%3Asakshammalik260-cse) · [Public repositories](https://github.com/sakshammalik260-cse?tab=repositories)

## Connect

I’m interested in collaborating on open-source infrastructure, backend services, and data processing.

[GitHub](https://github.com/sakshammalik260-cse) · [LinkedIn](https://www.linkedin.com/in/saksham-cse/) · [Portfolio source](https://github.com/sakshammalik260-cse/Saksham-portfolio)
