# fair-vid.github.io

[ISD2026 Supplement | Digital Twin Architecture for AI-Infused IS Development](https://fair-vid.github.io/)

## Project overview

FAIR-VID is a research framework for a transparent, process-mined digital twin of international university admissions. It connects structured application records, applicant documents, video/audio interview evidence, and historical process events. Specialized agents turn source material into inspectable artifacts; interpretable models can recommend the next process state at decision junctions. AI-generated evidence is not itself an admissions decision: consequential decisions remain with authorized people.

This repository contains the static companion website: HTML pages, shared CSS, and research figures. It does **not** contain the executable notebooks or the Zenodo event-log dataset. Follow the links below for those materials.

## What is in this repository

- [`index.html`](index.html) — architecture and project overview.
- [`documents.html`](documents.html) — OCR, document understanding, reconciliation, and eligibility workflow.
- [`video.html`](video.html) — mock interview, audio, transcript, and visual-analysis workflow.
- [`process-mining.html`](process-mining.html) — event abstraction, state-centric modeling, replay methodology, and a synthetic-data demo.
- [`notebook-to-enterprise.html`](notebook-to-enterprise.html) — prompt-guided transition from Colab prototypes to local/server-side Python.
- [`assets/site.css`](assets/site.css) and [`images/`](images/) — website styling and diagrams/figures.

The site describes the research architecture and points to its implementation; it is not itself a runnable admissions system.

## Dataset information

### Curated admissions event log

The curated university-admissions event log used in the analysis is hosted on Zenodo:

- **DOI / record:** [10.5281/zenodo.24541398](https://doi.org/10.5281/zenodo.24541398)
- **Contents:** event log prepared for analysis of real admissions processes and the digital-twin framework.
- **Privacy and curation:** identifiers were randomly replaced while preserving referential integrity; event and bind labels were manually verified; timestamps were shifted in time.

The dataset is large and is not included in this website repository. Download it from Zenodo and consult the record for its files, metadata, and reuse conditions before analysis.

### Synthetic demonstration data

The public process-mining Colab demo uses synthetic event-log data so readers can run the replay workflow without exposing applicant records. Synthetic demo data and the curated Zenodo event log are different resources; the former is not a copy of the real admissions data.

## Code and reproducibility materials

The Google Colab notebooks are the executable research/demo materials. Start with **RecordVideo** for the video branch, or use the process-mining simulation directly. The notebook chain is intentionally modular: follow the “next notebook” links at the end of each notebook to continue through the workflow. Some branches can be explored in parallel. Notebook links and sharing settings can change; a Colab link may require signing in or requesting access.

The paper’s data-and-code availability statement also points to these implementation repositories:

- [fair-vid/video-multimodal-pipeline](https://github.com/fair-vid/video-multimodal-pipeline) — video and multimodal pipeline code.
- [fair-vid/admissions-digital-twin-agents](https://github.com/fair-vid/admissions-digital-twin-agents) — admissions digital-twin agent code.
- [fair-vid/admission_prompts](https://github.com/fair-vid/admission_prompts) — prompts and structured admissions knowledge resources; details are below.

These are separate repositories from this static website. Consult each repository’s README and license for its exact contents, setup, and reuse conditions.

### Video and interview-analysis chain

| Notebook / stage | Link |
| --- | --- |
| Record a mock interview (recommended video entry point) | [RecordVideo.ipynb](https://colab.research.google.com/drive/1mqcCrypaK3u_kvs7nSqX4XTvBgq4-shK) |
| Use pre-recorded mock interview data instead | [Alternative mockup-data notebook](https://colab.research.google.com/drive/1er0wrqpFetVXZdTNmvhWkW0yL-E55jkI?usp=sharing) |
| Extract interview audio | [Audio extraction notebook](https://colab.research.google.com/drive/1jTYrU0brHLeMTI65ZzKUDjL8iiCGddPp?usp=sharing) |
| Transcribe interview audio | [Speech transcription notebook](https://colab.research.google.com/drive/1tXdu3AAVjaYeGjpG8k5sA4Dk2SB9Z-u3) |
| Evaluate transcript quality and scripted/AI-generated signals | [Transcript evaluation notebook](https://colab.research.google.com/drive/1VZXmuQiw5mCzvcPNE4aqbMLn5OZ1R7tY?usp=sharing) |
| Optional audio emotion and prosody branch | [Audio emotion analysis notebook](https://colab.research.google.com/drive/1fcOBNAjy_B7p3Kh0TOKgiHhwlrALUFx9) |
| Visual/behavioral evidence | [MediaPipe interview analysis notebook](https://colab.research.google.com/drive/1s4_BvYwYsaTTuakjWip8A79VdepowvgY?usp=sharing) |
| Visual context / frame description | [Frame-description notebook](https://colab.research.google.com/drive/1U9PIyh6PXFiF16VqXzZFDgWQLS2eh0e5?usp=sharing) and [additional frame-description link](https://colab.research.google.com/drive/1ThA8ufpb5nNg08C7bVWvTUa_A3z_dVQw?usp=sharing) |

### Document-analysis chain

| Notebook / stage | Link |
| --- | --- |
| OCR starting point | [Tesseract document OCR notebook](https://colab.research.google.com/drive/1RfXAZ_5rwYmLdAiHPgm-bDOBrQu2T7Sw?usp=sharing) |
| Local vision-language document understanding | [Ollama document-understanding notebook](https://colab.research.google.com/drive/12eEfiEB9rIf1RZOIISw-uE_b_mE42xBL?usp=sharing) |
| Document understanding / aggregation stage linked by the notebook chain | [Document-analysis notebook](https://colab.research.google.com/drive/1sKlfIo8cUbtpVSTJmJmWE4YvY_qI3I3_?usp=sharing) |
| Document-level executive summaries | [Executive summarization notebook](https://colab.research.google.com/drive/1wdxxvESwaSx3S99JUdL9_6hCNnCeCSUC?usp=sharing) |
| Applicant-level scholarship estimation | [Gemini scholarship-estimation notebook](https://colab.research.google.com/drive/1M4ozjZU_8OOigFIomONNEyBREeonoT7i?usp=sharing) |
| Reconcile extracted document evidence | [Document reconciliation notebook](https://colab.research.google.com/drive/1T92JMD3UEdxf0viVcqQNXQP7nBSZHLPj?usp=sharing) |
| Check eligibility against the knowledge base | [Admission eligibility notebook](https://colab.research.google.com/drive/1FXYiDOmhdmUW1mfhxW84IJsoQAiDkVxw?usp=sharing) |

The notebook labels and next-step links have changed across versions. When a displayed label differs, use the next-step guidance in the notebook you opened rather than assuming every stage is a single fixed linear chain.

### Process-mining demonstration

[Process Mining Simulation.ipynb](https://colab.research.google.com/drive/1_-3uCwUr08i6PGnSXXgrZESqkT0GqiNm?usp=drive_link) demonstrates time-based sessionization, domain-weighted event abstraction, trace-prefix/state construction, next-activity prediction, and replay metrics using synthetic data.

### Prompts and admissions knowledge base

The companion [`fair-vid/admission_prompts` repository](https://github.com/fair-vid/admission_prompts) contains the project’s prompt and knowledge-base materials. It covers document classification and extraction, credential/eligibility checks, interview and video analysis, evaluation/scoring, data-generation prompts, and notebook-to-script adaptation/update prompts. Its [`admissions-knowledge-base`](https://github.com/fair-vid/admission_prompts/tree/main/admissions-knowledge-base) organizes machine-readable admissions requirements, grading information, and exception rules for use by document-understanding and eligibility workflows.

Prompts and knowledge files are inputs to particular notebooks/scripts, not a standalone model or a substitute for institutional review. Review and version the prompts and knowledge data used in any experiment.

## Usage

1. Choose the relevant Colab link above; for the video demonstration, begin with **RecordVideo.ipynb**.
2. Read the notebook instructions, run its setup cells, and provide only the input data requested by that notebook.
3. Use the “next notebook” link at the end to follow the connected chain. Use the alternative mockup-data notebook if you do not want to record a video.
4. For process-mining reproduction, open the simulation notebook and use its synthetic input. For analysis of the curated event log, obtain the data from Zenodo and follow that record’s documentation and terms.
5. Inspect the intermediate outputs (for example, extracted text, transcripts, structured JSON, and replay results), not only the final scores.

Do not upload identifiable applicant records, documents, audio, or video to a public notebook or third-party service. Follow your institution’s ethics, consent, data-protection, and model-provider requirements. The project’s research architecture favors locally controlled processing for identifiable evidence.

## Requirements

There is no single dependency file for this static website or for all research notebooks. Notebook requirements vary by branch; use each notebook’s setup cells and instructions. Depending on the workflow, they can include:

- a Google account and Google Colab runtime (and Drive access where requested);
- Python packages installed by the notebook;
- Tesseract OCR, Whisper/transcription support, MediaPipe, or local Ollama/model access for the corresponding document or video stages;
- an API key only for notebooks that explicitly use an external model provider.

Check the notebook’s current package versions, hardware/runtime expectations, model names, and input/output paths before running it. The site itself has no Python runtime dependency.

## Methodology at a glance

The research workflow makes evidence transformations and process decisions inspectable:

1. Extract evidence from structured records, documents, interviews, and historical event logs.
2. Save intermediate artifacts and validate outputs against the relevant schema or review step.
3. For process mining, group events into working sessions, abstract domain-relevant actions, encode trace prefixes as process states, and train interpretable models to predict next activities.
4. Evaluate replay behavior using process-level metrics and examine divergence rather than reporting only an aggregate score.
5. Keep evidence generation separate from consequential admissions decisions; authorized staff retain responsibility for those decisions.

See [`process-mining.html`](process-mining.html), [`documents.html`](documents.html), [`video.html`](video.html), and [`notebook-to-enterprise.html`](notebook-to-enterprise.html) for the corresponding diagrams and detailed explanations.

## Citations

The associated PeerJ Computer Science manuscript is:

> *A Reproducible AI Agent Architecture for Transparent Admissions: From Notebook Based Tools to a Process Mined Digital Twin.*

The supplied manuscript names Algirdas Laukaitis as author, but does not provide publication year, volume, pages, or a DOI. Add the final journal citation and DOI here when available. The companion site is [fair-vid.github.io](https://fair-vid.github.io/).

For the curated event-log dataset, cite its Zenodo record: [https://doi.org/10.5281/zenodo.24541398](https://doi.org/10.5281/zenodo.24541398). Follow the Zenodo record for its recommended citation and applicable terms.

## License and contributions

No `LICENSE` file or formal contribution guide is present in this website repository, so this README does not grant a license to its code or figures. The `admission_prompts` repository has its own licensing files; check that repository directly before reusing its materials (its README and `LICENSE` currently indicate different license terms).

For corrections to this companion site, open an issue or pull request in [fair-vid/fair-vid.github.io](https://github.com/fair-vid/fair-vid.github.io). Do not include private applicant data in issues, pull requests, or example files.
