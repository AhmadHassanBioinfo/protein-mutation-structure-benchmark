# Protein Mutation Structure Benchmark

A curated benchmark of 31 paired wild-type (WT) and single-site mutant X-ray crystal structures from the Protein Data Bank, used to test how accurately computational methods predict mutant protein structures.

**Methods benchmarked:** FASPR (side-chain repacking), MODELLER 10.9 (comparative modeling), AlphaFold 3 (AlphaFold Server, seed 1) and OpenMM molecular dynamics (AMBER14 / OBC2, 50 ps), plus a WT-vs-mutant crystal baseline.

**Metrics:** global Cα-RMSD, local 5 Å pocket RMSD and mutated-residue RMSD, with bootstrap confidence intervals, Friedman and Holm-corrected Wilcoxon tests.

## Contents

| Path | Description |
|---|---|
| `Mutation_Structure_Benchmark_Pipeline.ipynb` | Google Colab notebook: dataset construction, predictions, evaluation, statistics |
| `Mutation_Structure_Benchmark_Report_corrected.pdf` / `.docx` | Written report |
| `FINAL_benchmark_dataset.csv` | The 31 WT/MT pairs with sequences and structural annotations |
| `benchmark_results_per_pair.csv` | RMSD of every method on every pair |
| `stats_*.csv` | Median/CI/success-rate tables, pairwise tests and subgroup tables |
| `Fig1_Dataset_Statistics.png`, `benchmark_comparison.png`, `median_rmsd_bars.png` | Dataset statistics and benchmark comparison figures |

## Data

The cleaned experimental structures and all predicted mutant structures are on Zenodo: https://doi.org/10.5281/zenodo.25131539

Note on numbering: the mutation label (for example `E60Q`) uses the 1-based index in the cleaned ATOM chain (`atom_mut_idx`). PDB author numbering is in `pdb_resnum` / `mutation_pdb`, and UniProt numbering in `seq_pos`.

## Running the notebook

1. Open the notebook in Google Colab and choose a GPU runtime (needed for OpenMM).
2. Get a free MODELLER academic license key from the Sali lab website and store it in Colab Secrets as `MODELLER_LICENSE_KEY` (do not commit it).
3. Create `My Drive/Mutant_Benchmark/` and put `FINAL_benchmark_dataset.csv` in it. By default (`REBUILD_DATASET = False`) the notebook reuses this dataset; set it to `True` to rebuild from the live RCSB database (results may differ).
4. AlphaFold 3 is a manual step: export the job files from the notebook, run them on AlphaFold Server, put the downloaded ZIPs in `pred_AF3/` and run `extract_af3_models()`.
5. Run the evaluation (Section 4) and statistics (Section 5) cells.

## Citation

If you use this dataset, please cite the Zenodo record: https://doi.org/10.5281/zenodo.25131539
