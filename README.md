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

The chart above is a snapshot computed from the RC11 CSV files. The interactive **Corpus Explorer** (`index.html`) loads the CSV files directly and recalculates its statistics in the browser. It offers BM25-ranked retrieval, exact-phrase and all-keyword search, focused contextual discussion and individual-segment views, year/speaker/constituency filters, optional automatic annotation filters, paginated excerpts, links to original PDF pages, and filtered CSV exports.

### Open the interactive dashboard

On GitHub, the README displays the static chart; interactive search requires **GitHub Pages**. With the files in the repository root, navigate to **Settings → Pages**, select **Deploy from a branch**, choose the main branch and **/(root)**, then save. Use the published site URL shown on the Pages settings screen. The CSVs and `index.html` must remain in the same directory.

To preview locally, start a simple HTTP server in the extracted folder:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`. Alternatively, open `index.html` and use **Open local CSVs** to select `segments.csv`, `documents.csv` and optionally `annotations.csv` if local browser file-access restrictions prevent automatic loading.

The dashboard has no external JavaScript dependencies or external search service. Search runs locally in your browser. Counts are descriptive, and automated annotations are not human-validated ground truth.

### Search modes

The search engine operates on the original speech segments in `segments.csv`. Search mode determines **how segments are retrieved**; result view determines **how those segments and their context are displayed**.

| Search mode | Matching behaviour |
| --- | --- |
| **Ranked search (BM25)** (default) | Whole-word lexical retrieval. Unquoted terms generate candidates if any term matches; quoted phrases must occur as an ordered, contiguous token sequence. |
| **Exact phrase** | Matches the complete query as consecutive whole-word tokens in the specified order, ignoring case, punctuation separators and spacing. Relevance is based on phrase occurrence count. |
| **All keywords (original)** | Requires every query term to occur as a case-insensitive substring; double quotes group a literal phrase. |

For example, `klinik manjoi` retrieves lexical candidates in BM25 mode, whereas `"klinik kesihatan manjoi"` in BM25 mode requires the contiguous three-word phrase. Exact phrase mode applies that constraint to the complete query without requiring quotation marks. The search engine does not use embeddings, stemming, synonym expansion, a large language model (LLM), or retrieval-augmented generation (RAG).

### BM25 retrieval and contextual matching

The browser builds a corpus-wide inverted index on demand. Text is normalized to Unicode NFC and lower case; BM25 and exact-phrase search use Unicode letters, numbers and combining marks as word-token components. BM25 uses the Okapi BM25 formulation with positive inverse document frequency (IDF), `k1 = 1.2` and `b = 0.75`. For each distinct query term, the score contribution is:

`IDF(t) = ln(1 + (N - df(t) + 0.5) / (df(t) + 0.5))`

`BM25(d,q) = sum[IDF(t) × tf(t,d) × (k1 + 1) / (tf(t,d) + k1 × (1 - b + b × |d| / avgdl))]`

Here, `d` is a speech segment, `N` is the number of segments, `df(t)` is the number of segments containing term `t`, `tf(t,d)` is its frequency in the segment, `|d|` is the segment's token length, and `avgdl` is the corpus-wide mean token length. The index uses all loaded segments, before metadata filtering. Query terms are deduplicated. Scores are query-relative relevance scores, **not confidence probabilities or measures of search accuracy**.

When **Contextual discussion** and BM25 are selected, the additional **Context match** control determines which retrieved segments can anchor a discussion:

| Context match | Requirement |
| --- | --- |
| **Close key terms (40 words)** (default) | All distinct key terms must occur within a shortest contiguous window of at most 40 word tokens in one segment. |
| **All key terms in a segment** | All distinct key terms must occur in one segment, without a proximity limit. |
| **Any BM25 word** | Retains the broader BM25 candidate set, including any matching query word, subject to quoted-phrase and metadata constraints. |

The first two options omit a small fixed list of common Malay and English function/question words when deciding which key terms must co-occur (see `contextStopwords` in `index.html`); if all query terms are in that list, the original terms are used. This does not remove them from the BM25 ranking calculation or relax quoted-phrase constraints. The proximity rule is a lexical precision aid, not a semantic relevance test.

### Result views and focused contextual discussion

- **Individual segments:** shows each matching speech segment separately, with excerpts, original speaker metadata, applicable automatic labels, and source PDF links; relevance is the default sort when switching to this view.
- **Contextual discussion** (default for a non-empty query): groups matching turns and supported nearby question/response turns into focused exchanges. The default order is newest discussion date first; the original Hansard segment sequence is retained within each exchange. Relevance ordering uses the maximum matching-segment score in the exchange, and oldest-first ordering is also available. An empty query returns the individual-segment browse view.

The contextual reconstruction is deterministic and rule-based:

1. Group segments by `hansard_id` and reconstruct source order using the numerical suffix of `segment_id` (falling back to CSV order if the suffix is missing or non-unique).
2. Detect coarse source blocks from procedural cues such as oral-question introductions, numbered questions, debate invitations and session transitions. Classify source blocks as oral-question, debate/speech, or nearby transcript.
3. Retrieve matching segments with the chosen search mode and apply the proximity and metadata filters where applicable.
4. Form match-centred focused exchanges. Nearby matching turns may be grouped if the gap is short (at most three intervening segments) and intermediate turns satisfy the continuity rules. Adjacent nonmatching questions or responses are retained only when the linkage rules support them, such as a numbered question followed by a response or a speaker/constituency reference and response cue. Unrelated earlier subquestions are not included merely because they share a source block. Overlapping focused ranges are merged within the same Hansard document.
5. Display the focused exchange in source order, distinguishing **Search match** from **Linked / intervening context**. Use **View full source block** to inspect the complete original block, including turns outside the focus, and **Read full speech** to inspect the untruncated segment.

The **Discussion type** filter distinguishes all transcript blocks, oral-question sessions, debate/speech blocks and nearby transcript. Automatic speaker-function and issue-category filters, year, speaker type, speaker, and constituency filters apply to the matching segments. Linked/context-only turns can have different speakers, functions or issues, because the surrounding exchange is intended to provide provenance rather than an additional set of search hits.

#### Worked example: Klinik Kesihatan Manjoi

With RC11, the query `klinik manjoi` using BM25, **Contextual discussion**, **Close key terms (40 words)**, all discussion types, no metadata filters and newest-first sorting retrieved 13 matching segments. The focused implementation returned eight exchanges containing 15 segments (13 search matches and two contextual/intervening turns). In particular, the 29 November 2024 result starts with the question raised by Mohd Hafez Sabri (Manjoi), segment `penyata-rasmi-29-november-2024-edited-0043`, followed by the response from Sivanesan Achalingam, segment `penyata-rasmi-29-november-2024-edited-0044`. Earlier questions about Hospital Tapah in that source block are available on demand rather than displayed as part of the focused exchange.

This is a functional regression example, not a manually adjudicated relevance or question–answer accuracy benchmark. The number of groups, matches and context turns depends on query, options and corpus version.

### Search-result exports and reproducibility

**Export results** (`PHC_search_results.csv`) contains all filtered matching segments in individual-segment view, using the original core CSV fields. **Export discussions** (`PHC_discussions.csv`) contains the focused exchanges, including matched and linked/intervening context turns; expanding a full source block does not add its outside-focus rows to this export. Both exports include original segment IDs and source-document/page metadata.

The discussion export adds the following fields to the original core fields:

| Field | Description |
| --- | --- |
| `context_id` | Focused-exchange identifier, derived from the first included segment ID; query-dependent. |
| `source_context_id` | Identifier derived from the first segment ID of the reconstructed coarse source block. |
| `context_type` | Source-block category: `question`, `debate` or `nearby`. |
| `context_order` | One-based source-order position within the focused exchange. |
| `context_role` | Inferred display role; not a verified speech-function or question–answer label. |
| `search_match` | `1` for a segment satisfying the current retrieval and filter conditions; `0` for a contextual/intervening turn. |
| `search_mode` | `bm25`, `phrase` or `keywords`. |
| `match_score` | BM25 score or exact-phrase occurrence count for a matching segment; blank for contextual turns and original keyword search. |
| `key_term_window_words` | Shortest covering key-term span in word tokens, when calculated by the BM25 close/all-key-terms filters; otherwise blank. |

To reproduce an Explorer result, retain the corpus release/build identifier, the exact `index.html` version (e.g. repository commit SHA), raw query, search mode, result view, context-match option, discussion type, metadata filters and selected sort order, together with the exported CSV. Use the original segment ID, Hansard ID, date and PDF pages to locate and cite the source.

### Interpretation and limitations of Explorer results

There is no generative summarization or automatic factual answer synthesis: the Explorer presents excerpts from the corpus and allows the original transcript to be read. Corpus-level BM25 scores reflect term statistics, not semantic understanding. Co-occurrence of a place, institution or topic in a long speech does not prove that the terms refer to the same issue. Procedural markers, inferred linkage and the automatic speech/issue annotations can be missing or incorrect; a nearby response may address a different question, and a relevant response without sufficient linkage cues may be omitted. The contextual grouping has not been exhaustively validated against human-annotated question–answer pairs or a relevance benchmark. Consult the official Hansard PDF before interpreting or quoting a question–response relationship.

All searching, grouping, filtering and exporting run locally in the browser; the Explorer does not alter the published corpus CSVs. This documentation describes the focused-context Explorer implementation and is separate from the dataset build methodology.

## Repository / dataset contents

| File | Description | Records |
| --- | --- | ---: |
| `segments.csv` | Core corpus: segmented speech text and speaker metadata | 18,727 |
| `documents.csv` | Source PDF inventory, official URLs, dates, page counts and SHA-256 hashes | 72 |
| `annotations.csv` | Optional automatically generated speech and issue labels | 18,727 |
| `README.md` | Dataset documentation, methodology, limitations and integrity checks | — |
| `index.html` | CSV-driven interactive dashboard and focused contextual search for GitHub Pages | — |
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
