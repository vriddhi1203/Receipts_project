# Corpus

What's in `data/raw/`, why it was chosen, and roughly how much text it is.
Counts below were produced by extracting text from every PDF with `pypdf`
and counting pages and words — a one-off analysis script, not part of the
ingestion pipeline.

## Why these documents

Everything in the corpus is my own college coursework: lecture slides,
tutorial slides, topic notes, and question banks pulled straight from my
curriculum, plus a few self-study guides I made while learning Python and
AI concepts. The point of this sprint was to have a real, personally
meaningful corpus to ingest — material I actually need to query ("what
does the handbook say about X") rather than a generic public dataset,S
so retrieval quality is easy for me to judge by eye.

## By folder

| Folder | Files | Pages | Words (extracted) |
|---|---|---|---|
| `physical_2/` | 21 | 440 | ~31,250 |
| `physical_4/` | 6 | 355 | ~59,400 |
| `philosophy/` | 4 | 79 | ~28,500 |
| `Python_Files/` | 7 | 29 | ~8,200 |
| **Total** | **38** | **903** | **~127,300** |

### `physical_2/` — Physical Chemistry 2 (quantum chemistry)

Lecture slides (development of quantum theory through perturbation
theory), tutorial slides, and topic notes (Born-Oppenheimer, Hartree-Fock,
molecular orbital theory, valence bond theory, variational principle,
term symbols, spin/antisymmetric wavefunctions). 21 files, 440 pages,
~31,250 extractable words. Mostly slide decks, so word count per page is
low — a lot of the content is diagrams and equations that plain text
extraction won't capture well.

### `physical_4/` — Physical Chemistry 4 (group theory + transport phenomena/kinetics)

6 files, 355 pages, ~59,400 words — the densest folder by word count.
`Class-Slides-Section2.pdf` and `Class-Slides-TransportPhenomena_section4.pdf`
are unusually large on disk (~105 MB and ~144 MB respectively), almost
certainly from embedded high-resolution images rather than text volume —
worth keeping in mind once the loader/chunker exists, since these two
files will dominate ingestion time.

### `philosophy/` — Philosophy

4 chapter PDFs, 79 pages, ~28,500 words. The most text-dense material per
page in the corpus — these are prose chapters, not slides, so extraction
should be the cleanest of the four folders.

### `Python_Files/` — Python and AI study guides

7 files, 29 pages, ~8,200 words. Self-authored study guides (strings,
lists/tuples, dictionaries/sets, functions/recursion) plus two AI-concept
briefing documents. Smallest folder, but the most uniformly text-heavy per
page since there's no slide formatting to strip out.

## Per-file breakdown

### `physical_2/`

| File | Pages | Words |
|---|---|---|
| 1-Tutorial-slides.pdf | 5 | 315 |
| Atomic and Molecular Term Symbols.pdf | 32 | 3,259 |
| Born-Oppenheimer Approximation.pdf | 5 | 609 |
| Hartree and Hartree-Fock Theory.pdf | 33 | 3,567 |
| Lecture-1-3-Development-Quantum-Theory.pdf | 52 | 2,209 |
| Lecture-11-13-Particle-in-a-box-n-tunnelling.pdf | 35 | 1,725 |
| Lecture-14-16-Harmonic-oscillator.pdf | 19 | 754 |
| Lecture-17-18-Rigid-Rotor.pdf | 18 | 953 |
| Lecture-19-20-Hydrogen-atom.pdf | 48 | 2,658 |
| Lecture-21-22-Perturbation-Theory.pdf | 12 | 565 |
| Lecture-4-5-Classical-Wave-Equations.pdf | 6 | 353 |
| Lecture-6-10-Wavefunction-Theories-n-Postulates.pdf | 41 | 1,498 |
| Molecular Orbital Theory.pdf | 31 | 3,031 |
| Spin and Antisymmetric Wavefunction- 15-16 October.pdf | 14 | 2,381 |
| Tutorial-2-slides.pdf | 6 | 280 |
| Tutorial-3-slides.pdf | 8 | 480 |
| Tutorial-4-slides.pdf | 5 | 240 |
| Tutorial-5-slides.pdf | 12 | 361 |
| Tutorial-6-slides.pdf | 11 | 552 |
| Valence Bond Theory.pdf | 24 | 2,808 |
| Variational Principle - 30 September -14 October.pdf | 23 | 2,654 |

### `physical_4/`

| File | Pages | Words |
|---|---|---|
| CHEMF244-GroupTheory.pdf | 85 | 4,740 |
| Class-Slides-Section1.pdf | 62 | 7,066 |
| Class-Slides-Section2.pdf | 78 | 15,313 |
| Class-Slides-TransportPhenomena_section4.pdf | 53 | 16,076 |
| Kinetics.pdf | 52 | 2,861 |
| Viscosity-thermal-conductivity-kinetics (1).pdf | 25 | 13,307 |

### `philosophy/`

| File | Pages | Words |
|---|---|---|
| Chapter 1 .pdf | 17 | 6,228 |
| Chapter 2.pdf | 17 | 5,795 |
| Chapter 6 .pdf | 23 | 8,565 |
| Chapter 7.pdf | 22 | 7,910 |

### `Python_Files/`

| File | Pages | Words |
|---|---|---|
| AI TOOLS.pdf | 6 | 1,035 |
| Briefing Document_ Python Lists and Tuples.pdf | 3 | 896 |
| Comprehensive Study Guide_ Python Functions and Recursion.pdf | 3 | 1,178 |
| Essential Artificial Intelligence Concepts for Engineers_ A Briefing Document.pdf | 6 | 1,035 |
| Python Data Structures_ Lists and Tuples Study Guide.pdf | 3 | 1,141 |
| Python Dictionaries and Sets_ A Comprehensive Study Guide.pdf | 4 | 1,396 |
| Python Strings and Conditional Statements_ A Comprehensive Study Guide.pdf | 4 | 1,500 |

## Notes for ingestion

- Word counts are from raw `extract_text()` output — no cleanup, so
  headers/footers, repeated slide boilerplate, and OCR artifacts (if any)
  are included as-is. Treat these as rough orders of magnitude, not exact
  token counts.
- Several PDFs in `physical_2/` and `physical_4/` are slide decks with low
  text-to-page ratios — expect the chunker to need image/diagram-aware
  handling (or to just accept lossy coverage) for those files.
- The two oversized files in `physical_4/` are good candidates for an
  early manual test of ingestion performance on a large file, before
  trusting the pipeline on the rest of the corpus.
