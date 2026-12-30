# data/raw

The source documents the system answers questions from — the corpus. This
folder is gitignored (see root `.gitignore`): nothing inside it is committed
or pushed. It's mounted into the `backend` container at the same path, so
`data/raw/foo.pdf` on your machine is `data/raw/foo.pdf` in the container
too.

## What belongs here

Any document you want to be able to ask questions about: PDFs, plain text,
and eventually web pages (see the Status table in the root README for what
the ingestion pipeline currently supports). Keep material for one course or
topic together in its own subfolder rather than flattening everything into
`data/raw/`.

What doesn't belong here: anything that shouldn't leave your machine
(secrets, credentials) and anything not meant to be queried by the system —
this folder is corpus input, not general storage.

## Current corpus

- **`physical_2/`** — Physical Chemistry 2 (quantum chemistry): lecture
  slides, tutorial slides, and topic notes (Born-Oppenheimer, Hartree-Fock,
  molecular orbital theory, valence bond theory, variational principle,
  term symbols, spin/antisymmetric wavefunctions).
- **`physical_4/`** — Physical Chemistry 4: group theory
  (`CHEMF244-GroupTheory.pdf`) and transport phenomena/kinetics
  (`Class-Slides-Section1.pdf`, `Class-Slides-Section2.pdf`,
  `Class-Slides-TransportPhenomena_section4.pdf`, `Kinetics.pdf`,
  `Viscosity-thermal-conductivity-kinetics (1).pdf`).
- **`philosophy/`** — Philosophy: `Chapter 1 .pdf`, `Chapter 2.pdf`,
  `Chapter 6 .pdf`, `Chapter 7.pdf`.
- **`Python_Files/`** — Python and AI study guides: `Python Strings and
  Conditional Statements_ A Comprehensive Study Guide.pdf`, `Python Data
  Structures_ Lists and Tuples Study Guide.pdf`, `Briefing Document_ Python
  Lists and Tuples.pdf`, `Python Dictionaries and Sets_ A Comprehensive
  Study Guide.pdf`, `Comprehensive Study Guide_ Python Functions and
  Recursion.pdf`, `AI TOOLS.pdf`, `Essential Artificial Intelligence
  Concepts for Engineers_ A Briefing Document.pdf`.

This corpus is deliberately mixed-subject — useful for exercising
retrieval across unrelated topics, not just within one course.
