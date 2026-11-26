# Bicolorings of Steiner triple systems

**Preprint editions 1.0.** Papers I–II: 6 November 2026; Paper III: 14 November 2026. Each paper can be read independently. These manuscripts have not undergone journal peer review.

| Paper | English title | Título en español | Manuscripts |
|---|---|---|---|
| I | The exact block-type spectrum in the Colbourn–Dinitz–Rosa problem | El espectro exacto de tipos de bloque en el problema de Colbourn–Dinitz–Rosa | [EN](preprints/PAPER_I/01_manuscript/spectrum_en.pdf) · [ES](preprints/PAPER_I/01_manuscript/spectrum_es.pdf) |
| II | A proof of the Colbourn–Dinitz–Rosa conjecture | Una demostración de la conjetura de Colbourn–Dinitz–Rosa | [EN](preprints/PAPER_II/01_manuscript/profiles_en.pdf) · [ES](preprints/PAPER_II/01_manuscript/profiles_es.pdf) |
| III | Prescribed block types and abundance in bicolored Steiner triple systems | Tipos de bloque prescritos y abundancia en sistemas triples de Steiner bicoloreados | [EN](preprints/PAPER_III/01_manuscript/prescribed_en.pdf) · [ES](preprints/PAPER_III/01_manuscript/prescribed_es.pdf) |

Paper I characterizes prescribed block-type counts at sufficiently large admissible order, using physical typed absorption. Paper II constructs every admissible class-size profile by descent, edge coloring and the published small-order theorem.

[Shared formal companion, EN](preprints/PAPER_I/05_formalization/companion_en.pdf) · [Informe formal, ES](preprints/PAPER_I/05_formalization/companion_es.pdf) · [Source archive](archives/CDR_shared_Lean_source_7643193.zip) · [Internal audit](publication/JOINT_DOCUMENT_AUDIT.json) · [Repository structure](REPOSITORY_STRUCTURE.md) · [Citations](CITATION.md).

Run `python scripts/verify_repository.py` and `python scripts/verify_release.py`. These audits check the delivered bytes, finite certificates, archived axiom records, bilingual consistency and release artifacts. They do not invoke Lean. The companion distinguishes the spectrum endpoint, which uses the three standard Lean axioms, from the all-order endpoints, which also use the 49 recorded native decision certificates.

Theorem 6.2 of Paper I has a symbolic Lean proof, not a finite-enumeration proof. Appendix B prints the residual-intersection criterion and the proof dependencies. `python scripts/verify_intersection_evidence.py` checks the unchanged source and archived axiom report; the commands for an independent Lean rebuild are printed there. Full URLs are written in the PDF bibliographies.

This repository contains the first public preprint edition and its supporting documents. Development drafts and their Git history are not included. The shared Lean archive is unchanged.

| Zenodo record | DOI |
|---|---|
| Paper I, exact spectrum | [10.5281/zenodo.23987251](https://doi.org/10.5281/zenodo.23987251) |
| Paper II, conjecture | [10.5281/zenodo.23987256](https://doi.org/10.5281/zenodo.23987256) |
| Paper III, prescribed types and abundance | [10.5281/zenodo.24201563](https://doi.org/10.5281/zenodo.24201563) |

## Palomar registry / Registro Palomar

The Lean formalizations of Papers I–II (one shared development) and of Paper III are registered in [Palomar](https://palomar-registry.org), a registry of Lean-verified results that rebuilds the sources, checks the stated theorems against a Mathlib-only challenge file and replays the proofs in independent kernels.

| Work | Palomar | Lean source |
|---|---|---|
| Papers I and II | **Registered** as [PALOMAR-2026-11-07-000002](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-07-000002&version=1) (version 1, 7 November 2026) · [archived copy](https://github.com/PalomarArchive/jtraverso--cdr-palomar-kernel--853fb49173b4/tree/palomar/PALOMAR-2026-11-07-000002-v1/5d1e6fe301e5fc01c92f6145aa34fddfe9c2bd10) | [jtraverso/cdr-palomar-kernel @ 5d1e6fe](https://github.com/jtraverso/cdr-palomar-kernel/tree/5d1e6fe301e5fc01c92f6145aa34fddfe9c2bd10) |
| Paper III | **Registered** as [PALOMAR-2026-11-16-000019](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-16-000019&version=1) (version 1, 16 November 2026) · [archived copy](https://github.com/PalomarArchive/jtraverso--cdr-palomar-kernel--853fb49173b4/tree/palomar/PALOMAR-2026-11-16-000019-v1/dd0a6595d5c45372ffadd19a35e3775e9b930f55) | [jtraverso/cdr-palomar-kernel @ dd0a659](https://github.com/jtraverso/cdr-palomar-kernel/tree/dd0a6595d5c45372ffadd19a35e3775e9b930f55) |

*En español:* las formalizaciones en Lean de los Artículos I–II (un desarrollo común) y del Artículo III están registradas en Palomar (Artículos I–II: PALOMAR-2026-11-07-000002; Artículo III: PALOMAR-2026-11-16-000019).

BKLS is publicly registered as [PALOMAR-2026-11-06-000002 v1](https://palomar-registry.org/entry?id=PALOMAR-2026-11-06-000002&version=1), at the same source revision used by the frozen dependency. See the [public registration record](publication/audit/BKLS_PALOMAR.json).

Supplementary references [S1], [S2], etc. print the resource addresses in each PDF. The bibliography checker also checks actual PDF hyperlink destinations. The [publication checks](publication/RELEASE_CHECKS.json) supplement the retained mathematical audit; no new Lean build was performed.

The articles, companion and original figures are available under [CC BY 4.0](LICENSE.md). The Lean sources retain their upstream licenses.

[Download Papers I–II release v1.0](https://github.com/jtraverso/cdr-steiner-preprints/releases/tag/v1.0) · [Publication receipts and public-access verification](publication/zenodo/). All three Zenodo records are published.

Paper III extends the series to prescribed interior matrices for fixed numbers of colors, sparse completion, optimal leading counting and Pasch diversity. [Paper III package](preprints/PAPER_III/README.md) · [DOI](https://doi.org/10.5281/zenodo.24201563). Its source-bound reconstruction and release audit are checked by `python scripts/verify_cdr_iii.py`.

[Download Paper III release](https://github.com/jtraverso/cdr-steiner-preprints/releases/tag/paper-iii-v1.0).

[Paper III publication receipts and unauthenticated download checks](publication/zenodo/PAPER_III_PUBLIC_ACCESS_CHECK.json).
