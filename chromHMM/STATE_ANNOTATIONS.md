# HAP1 T2T chromatin state annotations

The annotations describe the two models bundled here. Join on model name and state ID together. For example, core15 E10 and comprehensive20 E12 both describe accessible active promoter-like chromatin. Comprehensive20 E10 instead describes accessible chromatin with weak active histone signal.

| File | Contents |
| --- | --- |
| `core15/emission_annotation.txt`, `comprehensive20/emission_annotation.txt` | One row per state with its original ID, full label, browser abbreviation and hex color. |
| `*/state_annotation_evidence.tsv` | Per-state rationale, retained bases, coverage, cross-model overlap, self-transition probability and every assay's emission probability. |
| `*/HAP1_*_segments.excluded_regions_removed.annotated.bed.gz` | Masked, zero-based, half-open BED9 tracks. Column 4 combines the state ID and abbreviation. Column 9 gives the legend color. Use the HAP1 T2T assembly for viewing and enable itemRgb in a UCSC track definition. |
| `state_overlap_bp.tsv` | Base pairs shared by each core15 state (rows) and comprehensive20 state (columns). |

## Evidence

Labels were assigned from each model's own emission matrix. An emission is the fitted probability that an assay is called present in a bin conditional on its state. Transition probabilities describe adjacent bins. The “dominant state in other model” covers the largest number of bases of the focal state. Its percentage uses the focal state's retained bases as the denominator, so reversing the comparison can change the percentage.

The two mask-filtered segmentations cover the same 3,050,921,000 bp in HAP1 T2T coordinates. The annotated BEDs preserve every retained segment boundary, including boundaries between related states. The models share seven input channels, so agreement across models provides a consistency check. The comprehensive model adds CTCF, RAD21, POLR2A, ARID1A, BRD4, PBRM1 and WT DRIP.

Promoter-like, enhancer-like, transcription-associated and Polycomb-like labels are interpretations of mark combinations. The supplied files lack independent TSS, enhancer, gene-body and repeat enrichments for this assembly. Exact regulatory positions and element activity therefore remain provisional. DRIP labels describe WT DRIP signal; the model has no RNase H control channel. CTCF/cohesin denotes a binding signature. Distinct states with little signal or similar H3K9me3 profiles retain separate IDs.

General chromatin-state terminology follows the [ChromHMM interpretation protocol](https://pmc.ncbi.nlm.nih.gov/articles/PMC5945550/) and [Roadmap chromatin-state documentation](https://egg2.wustl.edu/roadmap/web_portal/chr_state_learning.html).
