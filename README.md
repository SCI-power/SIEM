# SIEM study analyses

**Digital pathology guides paired sampling of contrasting immune effector profiles in lung cancer**

This repository accompanies the eight main figures and 18 supplementary figures. It contains 356 source files and 37 supporting files, including dependency lists, scoring definitions, cohort and fold metadata, and protocols referenced by the scripts. The files are grouped into 73 analytical modules.

[Panel index (CSV)](Figure_to_Script_Index.csv) · [Main figure 8](Figure_8/README.md) · [Supplementary figures](Supplementary_Figures/README.md) · [Third-party resources](THIRD_PARTY.md)

## Methods and software

[Software_and_Methods.md](Software_and_Methods.md) identifies method papers, external resources, analysis-specific software versions and the relevant scripts. Both the TCGA tile workflow and SIEM used Phikon-v2. See [Inputs and paths](PATHS.md) for the external data layout and [the Chinese guide](README.zh-CN.md) for per-figure entry points.

## Find the code for a panel

1. Open [Figure_to_Script_Index.xlsx](Figure_to_Script_Index.xlsx) from the repository root.
2. Select a figure in **Figures** or filter **Panels** by panel ID. For example, F8I denotes Figure 8, panel I. S18E denotes Supplementary Figure 18, panel E.
3. Use the A identifiers in **Modules** to find the required inputs. In **Module files**, filter by the same A identifier to obtain all relevant scripts. C identifiers refer to unique files in **File inventory**. Paths are relative to the repository root.

`Figure_to_Script_Index.csv` provides the same mapping in a single filterable table. A shared script appears under each panel and module that uses it. A panel can represent several analytical steps, and a schematic can refer to more than one analysis. The identifiers serve as lookups and do not define the order of execution.

## Examples

| Question | Modules | Files to inspect |
|---|---|---|
| How were spatial domains assigned in ACTS-30 section S1? | A38 | C201–C205 cover input preparation, NicheCompass, domain annotation and neighbourhood analysis. |
| How were clone size and pathological response compared? | A54 | C264–C267 contain the cell and clone analyses, response comparisons and resampling. |
| How did the two SIEM modes choose five sites? | A65, A72 | C334 implements diversity-guided selection. C335 implements PureTarget inference and selection. C387–C389 define, fit and evaluate the targeted strategy. |
| How were pairs confirmed and thresholds transferred? | A70, A73 | C367 and C369 apply RNA criteria. C391–C393 cover pooled transfer and sensitivity to recalibration. |

For SIEM, `SIEM` or `Diversity` denotes diversity-guided sampling in the analysis records. `PureTarget` denotes immune state-targeted sampling, and `HE_diversity` denotes the morphology-only comparator. Some original routines evaluate several strategies together. The manuscript and Supplementary Data 1 specify which comparisons are reported. The two additional lung adenocarcinoma series were inspected during development and support an exploratory technical transfer analysis.

## Inputs and execution

The repository is organised by figure. The individual analyses use Python, R and, for selected operations, C++ source and include files. Package-specific dependency lists are under `Environment/requirements`. Machine-specific directories have been replaced with project-relative paths and environment settings. Start in the repository root and review the module inputs and outputs before execution. An entry labelled **Analysis excerpt** contains the calculation from a larger script and may require objects created upstream.

Study accessions are listed in the manuscript under Data availability. Whole-slide images, count matrices, intermediate objects, feature caches and trained weights are external to this archive. Some steps require the original processing environment or earlier derived inputs. The accompanying source data workbook (Supplementary Data 1) provides figure-level numerical records. The archive does not include a standalone application or a single command to regenerate the manuscript.

The SIEM feature extractor uses separately obtained Phikon-v2 weights. The S2-grid comparison calls the p4, p5 and rectangular p6 single-section modules of [S2-omics](https://github.com/ddb-qiwang/S2Omics/tree/8b0146a0672edae73395a10f9b77072be4e3e90b). Access to third-party data, software and weights is subject to the respective providers’ terms.

## Original directory names

The source tree groups the scripts by figure and retains Chinese module names and comments. The English workbook gives the purpose and input requirements of each module. `README.zh-CN.md`, the directory guides and `Data_and_Code_Index.xlsx` preserve the original Chinese documentation. The prefixes M, P, CT and HX identify the manuscript project, upstream spatial analyses, CT processing and histology feature engineering, respectively. `Packages` contains source files extracted from earlier analysis archives. Earlier figure numbers in source names reflect development stages. Use the English workbook for the manuscript figure numbering.
