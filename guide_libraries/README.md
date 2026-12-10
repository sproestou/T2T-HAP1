# HAP1 T2T guide-library annotations

These tables show whether each Brunello or Jacquere SpCas9 guide retains its spacer and an NGG PAM at the corresponding locus in the HAP1 T2T assembly (`hap1_v1.0.fa`). Each TSV preserves the depositor's original row and adds the HAP1 sequence comparison. Counts below are library rows.

| Annotated library | Total | KEEP | FILTER | REVIEW | CONTROL | Original library |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| [Brunello](brunello.hap1.tsv) | 77,441 | 67,472 | 790 | 8,179 | 1,000 | [Addgene](https://www.addgene.org/pooled-library/broadgpp-human-knockout-brunello/) |
| [Jacquere](jacquere.hap1.tsv) | 60,550 | 54,488 | 187 | 5,875 | 0 | [Addgene](https://www.addgene.org/pooled-library/broadgpp-human-knockout-jacquere/) |

## Interpreting a guide

Start with `action` and `reason`. For a `FILTER` row, `changes` identifies the bases that differ.

| Action | Interpretation |
| --- | --- |
| `KEEP` | The 20-base spacer matches HAP1 and the PAM retains NGG. A change at the first PAM base is allowed and recorded as `PAM_N_changed`. |
| `FILTER` | The mapped HAP1 locus has a spacer substitution, loss of a required PAM G, or both. This flag describes a sequence difference. Residual cutting activity would require experimental testing. |
| `REVIEW` | The comparison was inconclusive. The reason identifies an absent or ambiguous hg38 site, uncertain HAP1 alignment, or an indel at the target, for example. |
| `CONTROL` | The depositor's gene label identifies a non-targeting control. Intergenic targeting controls are eligible for sequence comparison. |

The workflow identifies a unique exact spacer-plus-NGG site in hg38, then maps the site and its flanks to HAP1 T2T. A confident comparison requires one reported HAP1 alignment with MAPQ ≥30 and at least 50 aligned query bases flanking each side. The annotations assess sequence compatibility at this locus. Genome-wide off-target activity and guide performance are separate measurements.

## Coordinates and sequence changes

| Added columns | Interpretation |
| --- | --- |
| `source_contig`, `source_start0`, `source_strand`, `source_23mer` | The hg38 site and its guide-oriented 20-base spacer plus 3-base PAM. |
| `target_contig`, `target_start0`, `target_end0`, `target_strand`, `target_23mer` | The corresponding site and guide-oriented sequence on HAP1 T2T. |
| `mapq` | Mapping quality of the HAP1 alignment. |
| `changes` | Comma-separated substitutions from hg38 to HAP1 in guide orientation. Positions 1–20 span the spacer and 21–23 span the PAM. For example, `3C>T` means that spacer base 3 is C in hg38 and T in HAP1. |

Genomic starts are 0-based on the forward reference sequence for either strand. The HAP1 interval includes the start and excludes the end, spanning the full 23 bases. Brunello's original “Position of Base After Cut (1-based)” is a separate depositor column.
