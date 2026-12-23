A learning project covering a fast computational strain design for heterologous psilocybin production in *Saccharomyces cerevisiae* using genome-scale metabolic modeling (COBRApy) 
inspired by the works by Milne N et al., 2020 [PMID: 32224264]; Janevska, S et al., 2024 [PMID: 39487767].

## Summary
The project covers integration of a 5-step heterologous psilocybin biosynthesis pathway into yeast-GEM and application of fast, and application of FBA-based screening methods (FSEOF by Choi et al., 2010 [PMID: 20348305], FluxRETAP by Czajka J et al., 2025 [PMID: 40848245], BFS-based KO candidate discovery) to generate overexpression (OE) and knockout (KO) candidates.    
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

We used gseapy to perform an enrichment analysis for different subsets of the prioritized genes using KEGG and GO Biological process libraries.

## Key results
The detailed results of the BFS-based screening are reported in ko_starting_metab_competitors.tsv. FSEOF OE results filtered for monotonicity - in overexpression_targets_fseof_strict.xlsx, fluxretap overexpression and downregulation results - in fluxretap_downreg.tsv and fluxretap_upreg.tsv.
The brief summary  of the  prioritized OE and KO targets using different methods is in summary_annotated.xlsx.


