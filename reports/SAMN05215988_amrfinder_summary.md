# AMRFinderPlus combined-analysis summary

- Report rows: **33**
- Unique element symbols: **30**

## Scope counts

| Scope | Rows |
|---|---:|
| plus | 33 |

## Type counts

| Type | Rows |
|---|---:|
| AMR | 3 |
| STRESS | 4 |
| VIRULENCE | 26 |

## Detection-method counts

| Method | Rows |
|---|---:|
| BLASTP | 19 |
| COMPLETE | 1 |
| EXACTP | 10 |
| HMM | 1 |
| INTERNAL_STOP | 2 |

## Review flags

The following rows warrant manual sequence/context review:

| Element | Scope | Type | Method | Contig | Start | Stop |
|---|---|---|---|---|---:|---:|
| nleC | plus | VIRULENCE | INTERNAL_STOP | CP051631.1 | 208193 | 209206 |
| espX1 | plus | VIRULENCE | INTERNAL_STOP | CP051631.1 | 1878435 | 1879286 |

## Interpretation limits

- Core and Plus scopes are reported separately; Plus-scope detections are not equivalent to confirmed clinically relevant resistance determinants.
- A detected gene or mutation does not establish phenotypic antimicrobial resistance, gene expression, or clinical treatment response.
- Duplicate element symbols can represent distinct genomic loci and are retained as separate report rows.
- Method, identity, reference coverage, and genomic context should be reviewed before biological interpretation.
- This is an automated evidence summary, not a clinical or diagnostic interpretation.
