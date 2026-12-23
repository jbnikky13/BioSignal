# Functional comparison — DRAFT (not yet evidence)

Status: planning draft. No values below have been measured. Fill the columns only from tests run on a tagged release commit, and record the tool version, database version and date for each.

## Comparators

| Tool / resource | Type | Role in comparison |
|---|---|---|
| WHO GLASS dashboard | Aggregate AST surveillance | Reference for aggregate ingestion and denominators |
| NCBI AMRFinderPlus | Genomic AMR detection | Reference for genomic detection output |
| CZ ID (Chan Zuckerberg) | Cloud pathogen + AMR gene pipeline | Comparable integrated platform (source: PubMed 40329334) |
| AMRColab | AMR detection and visualisation | Comparable user-facing tool (source: PMC11493187) |
| Pathogenwatch | Genomic surveillance and AMR prediction platform | Comparable platform (source: PMC8128892) |
| amr.watch | Monitoring AMR trends from genomic data | Comparable trend-monitoring tool (source: PMC12643278) |
| Solu | Cloud platform for real-time genomic pathogen surveillance | Comparable surveillance platform (source: PMC11731562) |

Comparators were identified from a single web search. Each has not yet been read in full or tested; confirm scope and licence before use.

## Criteria (drawn from the paper's reviewer questions)

1. Input types accepted (aggregate AST, isolate metadata, FASTA/FASTQ, GFF3)
2. Preservation of provenance and source labels
3. Handling of missing values (explicit unknown vs inferred)
4. Separation of AST observations from genomic detections
5. Core/Plus and detection-type distinction retained in output
6. Denominator and comparability checks
7. Reproducibility: versions pinned, outputs re-runnable from the tagged release
8. Output interpretability for a non-specialist user
9. Setup effort and licence

## Test plan

- Same inputs to every tool where possible (e.g. SAMN05170351 public isolate).
- Record outcome per criterion as: supported / partial / not supported / not applicable.
- Report negative results too. Do not claim an advantage without evidence.
