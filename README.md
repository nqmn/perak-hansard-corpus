# Perak Hansard Corpus (PHC)

**A Malay-Language Dataset of State Legislative Assembly Proceedings in Malaysia (2020–2025)**

Corpus version: **v1.0-rc11** (dataset-only distribution).

## Overview

The Perak Hansard Corpus (PHC) is a structured textual dataset derived from the official legislative proceedings (Hansard) of the Perak State Legislative Assembly, Malaysia, covering 2020–2025. The language is predominantly Malay; original mixed-language content is retained in the extracted text.

The PHC is intended for corpus linguistics, natural language processing, legislative discourse analysis, text mining, information retrieval, computational social science and public policy research. It is a research corpus, not a trained NLP model or a human-validated annotation benchmark.

## Corpus statistics

| Measure | Count |
| --- | ---: |
| Hansard source documents | 72 |
| Source PDF pages | 6,478 |
| Speech segments | 18,727 |
| Words (whitespace-delimited) | 2,597,817 |
| Legislative member segments | 13,220 |
| Procedural segments | 5,311 |
| Royal address segments | 196 |
| Member segments with a populated constituency | 13,179 |
| Member segments with unresolved constituency conflicts | 41 |

The page count refers to all pages in the source PDFs, including non-speech pages. Segments are extracted units of speech and may not correspond one-to-one with complete speaking turns. In particular, royal addresses can be divided into numbered sections.

## Corpus overview and interactive explorer

![Corpus statistics, speech segments by year and speaker-type distribution](overview.svg)

The chart above is a snapshot computed from the RC11 CSV files. The interactive **Corpus Explorer** (`index.html`) loads the CSV files directly and recalculates its statistics in the browser. It offers keyword and exact-phrase search, year/speaker/constituency filters, optional automatic annotation filters, paginated excerpts, links to original PDF pages, and filtered CSV exports.

### Open the interactive dashboard

On GitHub, the README displays the static chart; interactive search requires **GitHub Pages**. With the files in the repository root, navigate to **Settings → Pages**, select **Deploy from a branch**, choose the main branch and **/(root)**, then save. Use the published site URL shown on the Pages settings screen. The CSVs and `index.html` must remain in the same directory.

To preview locally, start a simple HTTP server in the extracted folder:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`. Alternatively, open `index.html` and use **Open local CSVs** to select `segments.csv`, `documents.csv` and optionally `annotations.csv` if local browser file-access restrictions prevent automatic loading.

The dashboard has no external JavaScript dependencies or external search service. Search runs locally in your browser. Counts are descriptive, and automated annotations are not human-validated ground truth.

## Repository / dataset contents

| File | Description | Records |
| --- | --- | ---: |
| `segments.csv` | Core corpus: segmented speech text and speaker metadata | 18,727 |
| `documents.csv` | Source PDF inventory, official URLs, dates, page counts and SHA-256 hashes | 72 |
| `annotations.csv` | Optional automatically generated speech and issue labels | 18,727 |
| `README.md` | Dataset documentation, methodology, limitations and integrity checks | — |
| `index.html` | CSV-driven interactive dashboard for GitHub Pages | — |
| `overview.svg` | Static overview chart for the GitHub README | — |

The CSV files use UTF-8 with a byte order mark (UTF-8-SIG). Join the core corpus to document metadata using `hansard_id` and to optional annotations using `segment_id`. Both joins have validated keys. For text-only research, `segments.csv` is the primary file; use `documents.csv` for source attribution.

## Data dictionary

### segments.csv

| Field | Description |
| --- | --- |
| `segment_id` | Unique document-specific segment identifier for this release. |
| `hansard_id` | Source document identifier; foreign key to `documents.csv`. |
| `hansard_date` | Legislative sitting date (YYYY-MM-DD). |
| `page_start`, `page_end` | Inclusive, one-based PDF page range associated with the segment. |
| `speaker_raw` | Extracted speaker label after whitespace, punctuation and procedural-name normalisation; not a verbatim PDF label. |
| `speaker_name` | Normalised speaker identity or procedural role. |
| `speaker_type` | `member`, `procedural`, or `royal`. |
| `dun` | Constituency (Dewan Undangan Negeri), where applicable and resolved. |
| `dun_status` | `unresolved_conflict` flags conflicting constituency evidence; otherwise blank. |
| `text` | Extracted and cleaned speech text. |

### documents.csv

| Field | Description |
| --- | --- |
| `hansard_id` | Unique document identifier. |
| `source_pdf` | Original source PDF filename. |
| `source_url` | Official source PDF URL. |
| `page_count` | Number of PDF pages. |
| `segment_count` | Number of corpus segments from the document. |
| `sha256` | SHA-256 hash of the source PDF used in the build. |
| `royal_title_pages` | Number of separately identified royal title pages excluded from speech text. |
| `hansard_date` | Legislative sitting date (YYYY-MM-DD). |

### annotations.csv (optional)

| Field | Description |
| --- | --- |
| `segment_id` | Foreign key to `segments.csv`. |
| `speech_type` | Automatic speech-function label in Malay: `perbahasan`, `soalan`, `jawapan`, `prosedural`, `titah_diraja`, or `aduan`; empty when withheld for review. |
| `primary_issue` | Automatically assigned primary issue code, if any. |
| `issue_category` | Human-readable issue category corresponding to the primary issue. |
| `issue_labels` | JSON-encoded list of automatically assigned issue codes. |
| `speech_status` | `automatik`, `perlu_semakan`, or `perlu_semakan_usul_eksplisit`. |
| `calon_semakan` | Candidate speech label requiring review, where applicable. |
| `issue_status` | Automatic issue-label status or `arahan_persidangan` for procedural instructions. |

Blank metadata does not imply the absence of the corresponding feature in the underlying Hansard.

## Source and construction methodology

Source publisher: Dewan Negeri Perak (Perak State Legislative Assembly).

Official Hansard index: https://dewan.perak.gov.my/penyata-rasmi/

### Methodological basis

The development of PHC draws on the general domain-specific corpus development framework described by Imran Ho Abdullah, Anis Nadiah Che Abdul Rahman and Azhar Jaludin (2021) in *The Development of the Malaysian Hansard Corpus: A Corpus of Parliamentary Debates 1959–2020* (Section 3, especially Sections 3.2–3.4).

The Malaysian Hansard Corpus (MHC) methodology comprises acquiring Hansard PDFs from the official portal, converting them to plain text, cleaning conversion noise, adding structural markup, organising the corpus, and generating corpus statistics. PHC adapts this general workflow to Perak state-level legislative proceedings through independently implemented Python scripts. PHC does not use the ABBYY FineReader or WordSmith software reported in that study. Its representation is based on speech segments, linked CSV tables and source-level provenance rather than the MHC's plain-text structural markup.

### Corpus development pipeline

1. **Data acquisition and provenance.** Compile 72 official Hansard PDFs (2020–2025) from the Dewan Negeri Perak portal. Record document identifiers, sitting dates, source filenames, source URLs, PDF page counts and SHA-256 checksums in the document inventory.
2. **PDF text extraction.** Use Python and pdfplumber to extract page-level text while tracking physical PDF page numbers. The implementation includes a pdftotext fallback when pdfplumber is unavailable; the recorded RC11 build uses pdfplumber.
3. **Text cleaning.** Remove targeted structural artefacts such as repeated running headers, detected page-number footers and non-speech material. Exclude two identified royal title sheets from speech text. Normalise whitespace and targeted extraction artefacts without translating the original Malay and mixed-language content.
4. **Speech segmentation.** Identify speaker labels using rule-based patterns and segment the text according to speaking turns and legislative document structure. Retain inclusive source page ranges and distinguish legislative member speech, procedural speech and royal addresses. Royal addresses may be divided into numbered sections.
5. **Speaker and constituency metadata.** Resolve speaker names, titles, procedural roles and constituencies using attendance information, speaker aliases, reference tables and sitting-date context. Preserve the extracted label after normalisation separately from the canonical name; flag unresolved constituency conflicts rather than forcing uncertain assignments.
6. **Corpus structuring and optional annotation.** Generate linked, machine-readable CSV tables with unique segment and document identifiers. Keep automatic rule-based speech-function and issue annotations separate from the core speech corpus; these annotations are provisional and are not human-validated ground truth.
7. **Quality assessment and release.** Verify structural integrity, unique identifiers, linked records, segment counts, dates, page ranges and file hashes. Conduct targeted regression checks against source pages for previously identified extraction and attribution errors. Prepare reproducible segment and page samples for future independent human assessment.

### Computational reproducibility

The source release used Python 3.12.7, pandas 2.2.3 and pdfplumber 0.11.7. Source URLs and PDF checksums in `documents.csv` identify the inputs used for the corpus. The complete RC11 build archive (`Perak_Hansard_Corpus_v1.0-rc11.zip`) contains the generation scripts, reference data, pinned dependency list, automated regression reports and unlabelled review templates; these are deliberately omitted from this dataset-only distribution.

Exact end-to-end regeneration requires access to that build archive and the matching original PDFs. README documentation and checksums alone do not establish full computational reproducibility. Researchers interested in reproducing the dataset are encouraged to contact the author to discuss access to the supporting generation materials and collaborative validation.

## Data quality and limitations

- The corpus contains unique segment and document IDs, no empty speech texts or speaker names, and consistent segment counts, dates, and PDF page ranges.
- All 23 reported construction checks passed in the RC11 build. Targeted regression checks addressed previously identified issues with running headers, procedural labels, royal-address attribution, and speaker aliases. These checks are not a corpus-wide measurement of linguistic accuracy.
- Constituency information is populated for 13,179 of 13,220 legislative member segments (99.69% completeness). The remaining 41 entries are flagged as unresolved rather than filled with assumptions. Completeness is not accuracy.
- Transcription accuracy, speaker attribution accuracy and segmentation accuracy have not yet been measured using adjudicated human reference data. The RC11 build archive includes reproducible, unlabelled samples of 377 segments and one page per source document (72 pages), generated using seed 20261202. No human-validation accuracy percentage is claimed.
- Source spelling, OCR artefacts, unusual speaker labels, incomplete sentences, mixed-language content and residual segmentation errors may occur. Repeated text can represent genuine repeated utterances and is not necessarily a duplicate error.
- Automatic annotations are provisional, rule-based labels, not ground truth. Of 511 candidate complaint (`aduan`) labels, 53 are retained as automatic labels and 458 are withheld for review. All 737 candidate suggestion (`cadangan`) labels are withheld. These labels must not be used without appropriate validation to estimate the true prevalence of complaints or suggestions or compare legislators.
- PDF source hashes are recorded, but byte-for-byte equivalence of redownloaded PDFs and the original build inputs has not been independently verified. Full reconstruction of all 72 source PDFs in a separate environment remains unverified.
- Segment IDs are release-specific and can change when segmentation is revised. Reference the release, document and source page when citing an excerpt.

## Integrity verification

The three CSV files are unchanged, byte for byte, from the full RC11 build archive. Their SHA-256 checksums are:

| File | SHA-256 |
| --- | --- |
| `segments.csv` | `853323ced1e08fe744bc5643e0a635bf3f407629ebea7bcdd2262ae74469b6f5` |
| `documents.csv` | `14f7516b3601311cd09d7b80e413bad7937bbb676184c5c995d94538b18faabc` |
| `annotations.csv` | `9d8d30e3baa13bc8108caf70072d8b7528789adabed0a0d278b49b031986e276` |


The Mendeley dataset-only distribution contains the three corpus CSVs and README. This GitHub Pages distribution also includes the interactive dashboard, static overview chart and static-site configuration. The original build archive is retained separately.

## Quick start

```python
import pandas as pd

segments = pd.read_csv("segments.csv", encoding="utf-8-sig", keep_default_na=False)
documents = pd.read_csv("documents.csv", encoding="utf-8-sig", keep_default_na=False)
annotations = pd.read_csv("annotations.csv", encoding="utf-8-sig", keep_default_na=False)

# Core corpus with source provenance
corpus = segments.merge(documents, on="hansard_id", suffixes=("", "_document"),
                        validate="many_to_one")

# Optional automatic labels
corpus = corpus.merge(annotations, on="segment_id", validate="one_to_one")
print(corpus[["hansard_date", "speaker_name", "text"]].head())
```

## Citation and rights

Please cite the dataset as follows:

> Mokti, Mohd Adil (2026), “Perak Hansard Corpus (PHC): A Malay-Language Dataset of State Legislative Assembly Proceedings in Malaysia (2020–2025)”, Mendeley Data, V1, doi: 10.17632/3sr4smy9mz.1

**Persistent DOI:** [https://doi.org/10.17632/3sr4smy9mz.1](https://doi.org/10.17632/3sr4smy9mz.1)

Mendeley Data V1 is the repository release version; this dataset package retains the corpus build identifier v1.0-rc11. When quoting speech, also cite the corresponding official Hansard and source PDF page.

The underlying Hansard documents originate from the Perak State Legislative Assembly. This README does not assert that publicly accessible source material is automatically licensed for redistribution. The release's licence and any source redistribution permissions must be confirmed before public dissemination. Respect applicable rights and consider reviewing personal information before publication.


## Research applications and collaboration

PHC provides a research resource for Malay corpus linguistics, natural language processing (NLP), legislative discourse analysis, text mining, information retrieval, computational social science and public policy research. Potential extensions include speaker identification, named entity recognition, constituency-aware analysis, topic modelling, sentiment analysis, issue classification and Malay-language model development.

Researchers interested in reproducing PHC, improving the construction methodology, validating linguistic annotations or developing future NLP applications are invited to contact the dataset author, **Mohd Adil Mokti**, to discuss potential research collaborations and access to the supporting corpus generation materials. Please use the author contact information associated with the dataset publication or the repository maintainer's contact channels.

## Methodological reference

Imran Ho Abdullah, Anis Nadiah Che Abdul Rahman, & Azhar Jaludin. (2021). The development of the Malaysian Hansard Corpus: A corpus of parliamentary debates 1959–2020. *Jurnal Linguistik*, 25(1), 66–79.
