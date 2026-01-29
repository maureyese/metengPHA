# Metabolic Engineering for E.COLLIPHA Project

This repository contains one of the computational biology analyses conducted for the E.COLLIPHA project as part of the GOGEC Competition 2026.

> **Objective**: Optimize the production of PHA (Polyhydroxyalkanoates) polymer through metabolic engineering and medium optimization in *Escherichia coli*.

The initial model development was performed using Google Colab notebooks. Significant updates and the final code were subsequently integrated into this repository.

- **E.COLLIPHA Members involved**: Belinda Julieth Mejía Aguilera,  Ximena Cázares Mandujano
- **Advisor**: Mauricio Reyes-Elizondo
- **PI**: Dr J Claudio Moreno-Rocha

## Databases Used
1. **KEGG**: https://www.kegg.jp/
2. **BioCyc**: https://biocyc.org/
3. **EMBL-EBI BioModels**: https://www.ebi.ac.uk/biomodels/
4. **BiGG**: http://bigg.ucsd.edu/

## Python Library
- **COBRApy**: https://cobrapy.readthedocs.io/en/latest/index.html

## Model Selection
We selected the following metabolic model from BiGG:
> *Escherichia coli* str. K-12 substr. W3110: http://bigg.ucsd.edu/models/iY75_1357

**Model Statistics**:
- **BiGG ID**: iY75_1357
- **Genome NCBI ID**: NC_007779.1
- **Metabolites**: 1,953
- **Reactions**: 2,759
- **Genes**: 1,358
- **Publication PMID**: 24277855

### Model Download
The model was downloaded using the following commands:
```shell
!mkdir model/
!wget "http://bigg.ucsd.edu/static/models/iY75_1357.json" -O "model/iY75_1357.json"
```

The complete workflows are available in the following notebooks within this repository:
- `01_GeneralAnalysis.ipynb` - General metabolic model analysis
- `02_FattyAcidResidues.ipynb` - Fatty acid residue impact analysis

## Specific Objectives & Activities

### Objective 1
Identify the impact of different fatty acid compositions in *E. coli* for **Acetyl-CoA and NADPH production** in stationary phase.

> **Note**: The obtained values were later used in genetic circuit analysis through differential equations (in a separate repository).

### Objective 2
Identify key metabolic fluxes with the lowest and highest impact on Acetyl-CoA production (Reduced Costs Analysis).

### Objective 3
Identify key precursors with the lowest and highest impact on Acetyl-CoA production (Shadow Price Analysis).

## Analysis Description

### Part 1: Fatty Acid Residue Impact on Acetyl-CoA Production

We evaluated the relationship between **fatty acid substrate composition** and **Acetyl-CoA production (mmol gDW⁻¹ h⁻¹)** during stationary phase (growth rate = 0).

#### Fatty Acids Analyzed

The model utilize 13 different fatty acid transporters, including:
- **C18 fatty acids**: Octadecanoate (n-C18:0), Octadecenoate (n-C18:1)
- **C16 fatty acids**: Hexadecanoate (n-C16:0), Hexadecenoate (n-C16:1)
- **C14 fatty acids**: Tetradecanoate (n-C14:0), Tetradecenoate (n-C14:1)
- **C12 fatty acids**: Dodecanoate (n-C12:0)
- **C10 fatty acids**: Decanoate (n-C10:0)
- **Other**: Hexanoate (n-C6:0), Octanoate (n-C8:0), and others

We simulated **8,192 different combinations** of fatty acid medium compositions (flux values: 0 to 10 mmol/gDW/h per fatty acid) and compared results against a glucose control (10 mmol/gDW/h).

**Stationary Phase Configuration**:
- Biomass growth reaction was set to 0 (lower and upper bounds = 0)
- Acetyl-CoA production was set as the objective function via demand reaction
- NADPH and CoA production were also analyzed via demand reactions

**Residue 1** (Mixed fatty acids at -5 mmol/gDW/h each):
- Octadecenoate (n-C18:1)
- Hexadecanoate (n-C16:0)
- Octadecanoate (n-C18:0)
- Hexadecenoate (n-C16:1)

**Residue 2** (Single fatty acid at -10 mmol/gDW/h):
- Octadecanoate (n-C18:0)

---

## Results

| Condition | Acetyl-CoA (mmol/gDW/h) | NADPH (mmol/gDW/h) | CoA (mmol/gDW/h) |
|-----------|-------------------------|-------------------|------------------|
| **Residue 1** | 10.01 | 12.26 | 10.64 |
| **Residue 2** | 5.22 | 6.39 | 5.55 |
| **Glucose Control** | 2.01 | 2.50 | 2.14 |

Fatty acid-based media significantly outperformed glucose for Acetyl-CoA production. Residue 1 achieved **~5× higher production** compared to glucose control.

### Plot 1: `output/residues_comparison_production.svg`

![Metabolite Production Comparison](output/residues_comparison_production.svg)

**Metabolite production comparison between residues and glucose control.** Residue 1 (mixed fatty acids) showed the highest production rates for both Acetyl-CoA and NADPH.

### Substrate Impact Analysis

**Top 3 Substrates for Acetyl-CoA Production** (average increase per 10 mmol uptake):
1. Octadecenoate (n-C18:1) exchange: **+5.35 mmol/gDW/h**
2. Octadecanoate (n-C18:0) exchange: **+5.21 mmol/gDW/h**
3. Hexadecenoate (n-C16:1) exchange: **+4.76 mmol/gDW/h**

**Top 3 Substrates for NADPH Production**:
1. Octadecenoate (n-C18:1) exchange: **+6.37 mmol/gDW/h**
2. Octadecanoate (n-C18:0) exchange: **+6.21 mmol/gDW/h**
3. Hexadecenoate (n-C16:1) exchange: **+5.67 mmol/gDW/h**

### Plot 2: `output/metabolite_production_trends.svg`

![Substrate Impact and Production Trends](output/metabolite_production_trends.svg)

**Comprehensive substrate impact analysis.** The plot shows: (1) average increase in Acetyl-CoA per 10 mmol uptake of each substrate, (2) average increase in NADPH, and (3) comparison of top 5 fatty acid compositions vs glucose control.

---

## Flux Analysis

### Best Fatty Acid Mixture vs Glucose Control

We analyzed the best-performing fatty acid mixture (Acetyl-CoA production: **38.44 mmol/gDW/h**) compared to glucose control (2.01 mmol/gDW/h).

#### Top 10 Highest Fluxes - Best Fatty Acid Mix

1. H2O exchange: 1,000.00
2. ATP synthase (periplasm): 1,000.00
3. Cytochrome oxidase bo3: 999.26
4. O2 transport (periplasm): 965.13
5. O2 transport (extracellular to periplasm): 965.13
6. Iron-sulfur cluster repair: 891.00
7. NADH dehydrogenase: 573.96
8. Fe(III) reduction: 530.00
9. Fumarase: 502.18
10. NAD(P) transhydrogenase: 470.84

#### Top 10 Lowest Fluxes - Best Fatty Acid Mix

1. H2O transport (extracellular to periplasm): -1,000.00
2. H2O transport (periplasm): -1,000.00
3. O2 exchange: -965.13
4. CO2 transporter (periplasm): -395.73
5. CO2 transport (extracellular to periplasm): -395.73
6. Proton transport: -334.50
7. Polyphosphate kinase: -330.63
8. Pyruvate synthase: -313.94
9. Ammonia exchange: -259.07
10. Succinyl-CoA synthetase: -245.92

### Plot 3: `output/flux_comparison_fatty_vs_glucose.svg`

![Flux Distribution Comparison](output/flux_comparison_fatty_vs_glucose.svg)

**Flux distribution comparison.** The fatty acid mixture shows substantially higher metabolic activity across energy-generating pathways compared to glucose control.

---

## Shadow Price Analysis

Shadow prices indicate how much the objective function (Acetyl-CoA production) would increase if one additional unit of a metabolite became available. Positive shadow prices indicate bottleneck metabolites whose increased availability would enhance production.

### Best Fatty Acid Mixture

**Top 10 Positive Shadow Prices** (metabolites that would most increase Acetyl-CoA production):

1. 3-4-Dihydroxyphenylacetate: 0.9873
2. Glutarate: 0.9864
3. 3,4-Dihydroxyphenylacetaldehyde: 0.9771
4. 2-Hydroxyphenylacetate: 0.9771
5. 5-Oxopentanoate: 0.9763
6. 1,4-Dihydroxy-2-naphthoate: 0.9754
7. Menaquinol 8: 0.9321
8. Menaquinone 8: 0.9220
9. 2-Demethylmenaquinol 8: 0.9186
10. 2-Demethylmenaquinone 8: 0.9084

**Top 10 Negative Shadow Prices** (metabolites whose increased availability would decrease production):

1. Three linked disaccharide pentapeptide murein units: -2.3919
2. Three disaccharide linked murein units (crosslinked): -2.2850
3. Three disaccharide linked murein units (tetrapeptide crosslinked): -2.2129
4. Cardiolipin-related metabolites and murein units: (various negative values)

### Glucose Control

**Top 10 Positive Shadow Prices**:

1. DTDP-4-dehydro-6-deoxy-L-mannose: 0.9678
2. DTDP-L-rhamnose: 0.9507
3. 3-4-Dihydroxyphenylacetate: 0.9471
4. Glutarate: 0.9412
5. 2-Hydroxyphenylacetate: 0.9352

### Plot 4: `output/shadow_price_comparison_fatty_vs_glucose.svg`

![Shadow Price Comparison](output/shadow_price_comparison_fatty_vs_glucose.svg)

**Shadow price comparison.** Identifies key metabolic bottlenecks and constraints under different substrate conditions.

---

## Output Files

All analysis results are available in the `output/` folder:

### Data Files
- `metabolites_info.csv` - Complete metabolite catalog
- `reactions_info.csv` - Complete reaction catalog
- `fatty_acids_composition.csv` - All 8,192 simulated combinations
- `residues_comparison_summary.csv` - Summary of key conditions
- `flux_residue1.csv` - Flux distribution for Residue 1
- `flux_residue2.csv` - Flux distribution for Residue 2
- `flux_glucose.csv` - Flux distribution for glucose control
- `shadow_prices_residue1.csv` - Shadow prices for Residue 1
- `shadow_prices_residue2.csv` - Shadow prices for Residue 2
- `shadow_prices_glucose.csv` - Shadow prices for glucose control
- `shadow_price_summary.csv` - Curated summary of key shadow prices

### Visualizations
- `residues_comparison_production.svg` - Metabolite production comparison
- `metabolite_production_trends.svg` - Substrate impact analysis
- `flux_comparison_fatty_vs_glucose.svg` - Flux distribution comparison
- `shadow_price_comparison_fatty_vs_glucose.svg` - Shadow price analysis

---

## END