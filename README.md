# Metabolic imaging and spatial transcriptomics link macrophages and endothelium to vascular invasion in lung adenocarcinoma

## Analysis source code

This package contains the Python and R workflows underlying the study. It includes fixed model parameters, gene sets, input specifications and the aggregate inputs needed for selected analyses. The interactive application and manuscript figures are separate submission items. Obtain source data from the repositories listed in the manuscript and module guides.

## Start with the supplied inputs

Use Python 3.12 for the following examples. Extract the archive, change into `Analysis_code` and use a fresh virtual environment. Keep the directory structure intact. The four commands below install the core Python dependencies and run three analyses that require no patient records.

```sh
python -m pip install -r requirements.txt
python -B acrin_habitats/marginal.py
python -B interface_checks/regional_fit.py ../regional_estimates.csv
python -B ligand_network/network.py --out ../network_estimates
```

These examples compute marginal sign tests from scan summaries, regional regressions from residual cross-products and ligand–receptor support from expression and co-occurrence tables. The first writes to the console. Choose a new file and a new directory for the other two.

## Reproduce the clinical comparisons

Download the two original PLOS ONE workbooks listed in [CLINICAL.md](CLINICAL.md) to `../inputs`. Preserve their original formats. From this directory, run the commands below with a new output path for each analysis.

```sh
python -B verify.py --inputs ../inputs
python -B clinical.py flow --inputs ../inputs --out ../flow
python -B clinical.py association --inputs ../inputs --out ../associations
python -B clinical_reference/fixed_models.py --inputs ../inputs
python -B clinical.py transfer --inputs ../inputs --out ../transfer
python -B increments.py --inputs ../inputs --out ../increments
```

The fixed-model script compares fitted and archived coefficients and computes transfer estimates. The transfer and increment analyses perform resampling and require more time. For the full set of internal comparisons and sensitivity analyses, see [the clinical workflow](CLINICAL.md) and [the model definitions](clinical_reference/README.md).

**Supplementary Fig. 2f.** The standalone software package contains the built-in synthetic examples for the workflow illustration. Its simulated records play no role in the cohort analyses.

**Figure 7g.** The two models transferred to Osaka used age group, sex and smoking history, with SUVmax added to the second model. Both used coefficients fitted in 150 Kansai patients. They were evaluated in 221 Osaka patients. Kansai recorded vascular invasion and Osaka recorded venous invasion. CT solid diameter enters a separate comparison in the same 106 Kansai patients. MP2 and EC20 were analysed in the tissue series and are absent from all six clinical equations.

## Find an analysis

The table lists the starting material and the main analyses for each figure. Read the module guide before running a script. Unless noted otherwise, module commands run from the corresponding directory. Inputs named in the examples are placeholders for local copies of the required data.

| Paper location | Starting material | Analysis and instructions |
| --- | --- | --- |
| Fig. 1b–d, Fig. 7g, Supplementary Figs. 1 and 2a–e, Supplementary Table 1 | PLOS workbooks | [Clinical models and transfer](CLINICAL.md) |
| Fig. 1e–g, Supplementary Fig. 4, Supplementary Table 2 | NSCLC-Radiogenomics PET/CT, reviewed lesion selection and GSE103584 | [Image preparation](pet_rna/PREPARATION.md), [component selection](pet_rna/COMPONENTS.md), [PET–RNA analyses](pet_rna/README.md) |
| Supplementary Fig. 3 | ACRIN 6668 scans or matched measurements | [Habitat projection and marginal tests](acrin_habitats/README.md), [longitudinal uptake](pet_rna/README.md) |
| Figs. 2 and 4, Supplementary Figs. 5–6, 8 and 9, Supplementary Table 3 | Annotated GSE148071 and LuCaS+ expression data | [State labels and sampling](annotation_helpers/README.md), [programme discovery](cell_spatial/README.md), [cell and nucleus analyses](cell_programmes/README.md) |
| Supplementary Figs. 7 and 9a,b | Aligned myeloid matrices and cell labels | [Trajectory and ligand analyses](trajectory/README.md) |
| Fig. 3 and Supplementary Fig. 8 | GSE273378, deconvolution outputs or population-level coefficients | [C-SIDE and enrichment](enrichment/CSIDE_README.md), [local metabolism](spatial_metabolism/README.md) |
| Supplementary Fig. 10 | GSE103584 and a nine-lineage reference, or regional summaries | [Bulk expression](ligand_network/bulk/README.md), [ligand networks](ligand_network/README.md) |
| Figs. 5–6, Supplementary Figs. 11–15, Supplementary Table 4 | GSE273378, HTAN-LUAD, CosMx GSE346380 or regional cross-products | [Contacts](cell_spatial/CONTACTS.md), [spatial models](cell_spatial/README.md), [proximity](spatial_metabolism/README.md), [interfaces](interface_checks/README.md), [regional refits](interface_checks/REGIONAL.md) |
| Fig. 7a–f, Supplementary Figs. 16–18, Supplementary Table 5 | GSE273377, GSE298714, GSE13213 and annotation files | [Tissue and recurrence analyses](tissue/README.md), [paired agreement](tissue/PAIRED.md) |

For Table 1, use the PET–RNA estimates and the specimen-specific contrasts from the tissue workflow. The cohorts are separate. The scripts produce numerical outputs for the figures and tables. The presentation of those outputs is outside this package.

## Environments and data access

- The root [requirements.txt](requirements.txt) covers the clinical analyses and the three examples above. Other workflows have module-specific dependencies. Keep the image conversion, optional cNMF fit and original prototype training environments separate where indicated.
- The principal R environment used R 4.3.2. The bulk deconvolution workflow used R 4.4.3. See [Environment guide](ENVIRONMENTS.md) for the R packages and additional Python environments.
- Run Python with assertions enabled. On Windows, if R cannot create its session directory, set `TMPDIR`, `TEMP` and `TMP` to an existing writable temporary directory with no spaces for that session.
- Obtain source files under the terms of their repositories. [Clinical inputs](input_files.csv) and [tissue inputs](tissue/inputs.json) include file identifiers and checksums. Gene background files, aggregate tables and model parameters are read by the analyses. They do not contain raw patient records.
- Image-based analyses require reviewed masks and lesion selection. Spatial and cell-level workflows require the stated annotation, coordinate, reference or expression inputs. An analysis starting with fixed parameters or aggregate inputs reproduces that stage only. The full raw imaging and spatial processing pipelines require additional local material described in the module guides.
- Keep individual-level inputs and intermediate files in a controlled location outside the package. Do not combine patient or specimen identifiers across independent cohorts.
