# Selective Deferral Improves Streaming Entity Resolution on San Diego 311 Requests

**Tingrui You** (corresponding author) and **Jiayang Wu**<br>
Hainan International College, Beijing Language and Culture University, Lingshui, Hainan, China<br>
Correspondence: [yyting2006@163.com](mailto:yyting2006@163.com)

[Main paper, 13 pages](main.pdf) · [Supplementary information, 7 pages](supplement.pdf) · [Release v0.3.0](https://github.com/yyting2006-ai/deferral-streaming-linkage/releases/tag/v0.3.0)

## Downloads

- [LaTeX source for both documents](https://github.com/yyting2006-ai/deferral-streaming-linkage/releases/download/v0.3.0/pvldb_revision_source.zip) includes the figures, tables, bibliographies and template. Run `latexmk -pdf main.tex` and `latexmk -pdf supplement.tex` from the extracted directory.
- [Supplementary analyses](https://github.com/yyting2006-ai/deferral-streaming-linkage/releases/download/v0.3.0/Supplementary_Analysis_Code.zip) provide the paired estimates, capacity diagnostics, training-label audit, historical Splink comparison and worked example. The README identifies which steps require locally regenerated traces.
- [Empirical figure code and inputs](https://github.com/yyting2006-ai/deferral-streaming-linkage/releases/download/v0.3.0/data_figures_source.zip) reproduce Figures 2–5. See the [experiment map](../../ARTIFACT.md).

## Figures

| Figure | Page | Material |
|---|---:|---|
| [1. Searchable pending report](figures/fig0_concept.png) | 2 | [Prompt](figures/fig0_concept.prompt.txt) and [provenance](figures/fig0_concept.provenance.json) |
| [2. Matched F1 comparisons](figures/fig2_main_comparison.pdf) | 3 | [Per-fit scores](../../reproductions/revision_v2/figures/fig2_main_comparison.source_data.csv) and [paired differences](../../reproductions/revision_v2/figures/fig2_main_comparison.paired_differences.csv) |
| [3. Pair-count trade-off](figures/fig_pair_tradeoff.pdf) | 5 | [Integer pair counts](../../reproductions/revision_v2/reports/normalized_results.csv) and `analysis/plot_pair_tradeoff.py` in the figure archive |
| [4. Pairs and merge errors by age](figures/fig4_mechanism.pdf) | 6 | [Age-stratified values](../../reproductions/revision_v2/figures/fig4_mechanism.source_data.csv) |
| [5. Threshold sweeps](figures/fig3_risk_recall.pdf) | 9 | [March and May thresholds](../../reproductions/revision_v2/figures/fig3_risk_recall.source_data.csv) |
| [6. Chronological study design](figures/fig1_workflow.png) | 10 | [Prompt](figures/fig1_workflow.prompt.txt) and [provenance](figures/fig1_workflow.provenance.json) |

The captions of Figures 1 and 6 disclose ImageGen assistance. The LaTeX archive names the Figure 6 image `fig1_workflow_imagegen.png`. Its bytes match the [repository copy](figures/fig1_workflow.png).

![Chronological study design](figures/fig1_workflow.png)

## Verification and earlier versions

[Release checksums](SHA256SUMS.txt) cover the named downloads in [this release](https://github.com/yyting2006-ai/deferral-streaming-linkage/releases/tag/v0.3.0). Download the assets into one directory before running `sha256sum -c SHA256SUMS.txt`. The [paper checks](source_package_verification.json) record the source, author, replay and F1 checks. The [figure checks](plot_package_verification.json) link the empirical PDFs to the LaTeX sources.

The language edits, manuscript diffs, audit notes and revision checks retained in this directory document [v0.2.9 and earlier](https://github.com/yyting2006-ai/deferral-streaming-linkage/tree/v0.2.9/docs/paper). Their page and figure numbers refer to those versions. The [post-deadline audit](../../reproductions/round2/README.md) supplies additional replay evidence.
