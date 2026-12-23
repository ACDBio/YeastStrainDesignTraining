A learning project covering a fast computational strain design for heterologous psilocybin production in *Saccharomyces cerevisiae* using genome-scale metabolic modeling (COBRApy) 
inspired by the works by Milne N et al., 2020 [PMID: 32224264](https://pmc.ncbi.nlm.nih.gov/articles/PMC7232020/) and Janevska, S et al., 2024 [PMID: 39487767](https://pubmed.ncbi.nlm.nih.gov/39487767/).

## Summary
The project covers integration of a 5-step heterologous psilocybin biosynthesis pathway into yeast-GEM and application of fast, and application of FBA-based screening methods (FSEOF by Choi et al., 2010 [PMID: 20348305](https://pubmed.ncbi.nlm.nih.gov/20348305/), FluxRETAP by Czajka J et al., 2025 [PMID: 40848245](https://pubmed.ncbi.nlm.nih.gov/40848245/), naive BFS-based KO candidate discovery) to generate overexpression (OE) and knockout (KO) candidates.    
  - **ARO1/ARO2** were among the top OE targets and **ARO8/ARO9/BNA2** - among the KO targets — both consistent with published experimental strain improvements in psilocybin-producing yeast.     
  - The analysis also suggested the **SAM** axis as a potential OE target - an untested optimization hypothesis for the methylation-heavy final steps of the pathway.    

## Methods
### 1. Model integration and sanity checks

After adding the heterologous pathway to yeast-GEM:
- **Growth feasibility**: confirmed that the modified model still supports positive biomass flux under FBA (pathway integration did not break the model).
- **Mass balance**: verified atom conservation (sum of molecular formulas) across all added reactions.
- **Charge balance**: verified charge conservation across all added reactions where charge annotations were available.

### 2. FSEOF — overexpression candidate screening

**Flux Scanning based on Enforced Objective Flux (FSEOF)** identifies reactions whose flux must increase when product formation is progressively enforced.

Algorithm (step by step):
1. Solve standard FBA (maximize biomass) → record wild-type maximum growth.
2. Incrementally raise the minimum flux through the psilocybin production reaction (from 0 to its feasible maximum), in discrete steps.
3. At each step, solve FBA again and record fluxes through all model reactions.
4. Identify reactions whose flux **monotonically increases** with increasing product demand.

Interpretation: monotonically increasing flux = this reaction is a necessary supplier or bottleneck for the product pathway → its enzyme is an **overexpression candidate**.

### 3. FluxRETAP — gene-level prioritization

FluxRETAP builds on the same FVA-based flux-span tracking as FSEOF, but unlike FSEOF, which scores reactions by the trend of their flux as product demand increases, FluxRETAP scores each reaction by the overlap between its flux distributions at low and high production states (fitted as Gaussians, scored as the inverse overlap index). This makes FluxRETAP sensitive to whether a reaction’s feasible flux range must fundamentally shift, rather than just whether its mean flux trends in a particular direction.

### 4. BFS-based KO candidate discovery

A custom graph-based method to find genes whose products **compete for the pathway precursor** (e.g., L-tryptophan) by catalyzing alternative consumption routes.
The metabolic model is treated as a **bipartite graph** (metabolites ↔ reactions). Starting from the precursor metabolite(s), Breadth-First Search (BFS) expands outward through the reaction graph to discover competing branches.

### 5. Enrichment analysis

[GSEApy](https://academic.oup.com/bioinformatics/article/39/1/btac757/6847088) to perform an enrichment analysis for different subsets of the prioritized genes using KEGG and GO Biological process libraries.

## Key results
The detailed results of the BFS-based screening are reported in ko_starting_metab_competitors.tsv. FSEOF OE results filtered for monotonicity - in overexpression_targets_fseof_strict.xlsx, fluxRETAP overexpression and downregulation results - in fluxretap_downreg.tsv and fluxretap_upreg.tsv.
The brief summary  of the  prioritized OE and KO targets (for which standard gene names were available) using different methods - in summary_annotated.xlsx.

- **4 genes (ADO1, SER1, SER2, SHM2)** were prioritized as OE targets by both FSEOF and FluxRETAP.     
Three of these (SER1/2, SHM2) form the serine → one-carbon → methionine → SAM axis, directly supplying the methyl donor for PsiM's two methylations; ADO1 supports the adenylate/ATP pool required by PsiK and SAM synthetases. ADO1 is also involved in SAM regulation [PMID: 38658521], although literature evidence suggests that its KO results in an increase in SAM, not OE. Notably, three of the four consensus genes (SER1, SER2, SHM2) act upstream of SAM - at the serine / one-carbon entry point - rather than at the SAM synthetases themselves (SAM1/2, supported only by fseof_oe). This is consistent with serine feeding both the one-carbon → SAM axis (for PsiM) and tryptophan biosynthesis via TRP5 (for PsiD), and suggests the FBA-prioritized bottleneck is one-carbon supply rather than SAM synthesis per se.

> <sub>Engineering the SAM supply is a well-established strategy for methylated products in both E. coli and S. cerevisiae — e.g. creatine (SAM2 OE + ATP regeneration in Sheng Y et al., 2025 [PMID: 40396566](https://pubmed.ncbi.nlm.nih.gov/40396566/)), N-methylanthranilate (sahH co-expression in Walter T et al., 2020 [PMID: 32521697](https://pubmed.ncbi.nlm.nih.gov/32521697/)), 
melatonin (SAM cycle + ATP regeneration in Han J et al., 2026 [PMID: 42716400](https://pubmed.ncbi.nlm.nih.gov/42716400/)), bicavein/ferulic acid in yeast (MET3/14/16 OE in Zhang X et al, 2026 [PMID: 41933971](https://pubmed.ncbi.nlm.nih.gov/41933971/)), and FAME in yeast (ADO1 deletion + SAM2 OE in Wang L et al., 2024 [PMID: 38658521](https://pubmed.ncbi.nlm.nih.gov/38658521/)). The FBA-prioritized modules here match those published targets, supporting the biological plausibility of the result.</sub>

- 4 genes were prioritized as KO targets using the simple BFS-based method. Of them, **ARO8** and **ARO9** were predicted to not result in growth reduction below 80% of maximal growth. In S. cerevisiae, l-tryptophan is deaminated to indole-3-pyruvic acid by these aminotransferases.
Exactly these genes were deleted by Janevska et al., 2024 [PMID: 39487767](https://pubmed.ncbi.nlm.nih.gov/39487767/), along with BNA2, yielding in a fivefold increase of psilocybin titre. They also deleted ARO8/9 orthologs in *Aspergillus nidulans* resulting in resulted in a 10-fold increased psilocybin production.

- Another 51 targets were identified with FSEOF as overexpressio candidates, and 12 OE and KO targets - with FluxRETAP.

- When all prioritized targets were tested for enrichment (independent of their effect direction), the strongest enrichment signals fell into

  - **Pentose phosphate pathway / NADPH (KEGG PPP 16/27, GO NADP metabolic process 10/17, GO pentose-phosphate shunt 11/14)**,
  - **Aromatic amino acid / tryptophan biosynthesis (KEGG Phe/Tyr/Trp 12/17, GO aromatic AA family biosynthetic 8/12)**,
  - **Cysteine/methionine and one-carbon metabolism (KEGG 10/38, One carbon pool by folate)**.

## Limitations
> <sub>
> Scope of the summary: `summary_annotated.xlsx` is a host-gene prioritization layer only.
> Heterologous psilocybin pathway genes (PsiD/H/K/M) are excluded by design. FBA fluxes,
> yield/growth metrics, medium and constraint definitions are part of the full pipeline in
> this repository and are not reproduced in the summary table.
> </sub>

- **Method dominance.** The prioritized list is dominated by `fseof_oe` (up); `fluxretap`
  contributes both up and down calls, and `ko_bfs_depth1` contributes only `ARO8`/`ARO9` (down).
  Consensus across methods is narrow: only `ADO1`, `SER1`, `SER2`, `SHM2` are supported by two
  methods (all `up`). Enrichment therefore largely reflects the FSEOF-derived gene set, not a
  method-agnostic consensus.
- **Literature discrepancy for `ADO1`**. `ADO1` is `up` in this analysis, whereas published
  SAM-pool engineering in *S. cerevisiae* used `ADO1` deletion (with `SAM2` overexpression).
  The direction of intervention should be validated rather than taken literally from the
  method call.
- **Prioritization, not validation.** Genes listed here are FBA-prioritized hypotheses. They
  have not been validated experimentally and do not by themselves demonstrate improved
  psilocybin production or reproduction of Milne et al.
- **BFS depth > 1** was implemented but only tested at depth=1. Running at depth ≥ 2 requires careful curation of `excluded_expansion_metabolite_ids` (hub metabolites) to avoid combinatorial explosion.
- **RIC1 and other regulatory targets** are invisible to FBA-based methods by design. Complementary approaches would be needed to capture non-metabolic engineering targets.

