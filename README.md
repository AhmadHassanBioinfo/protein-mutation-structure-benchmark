# protein-mutation-structure-benchmark
Single-Site Protein Mutation Dataset & Structure Prediction Benchmark

This repository contains the data curation, structure modeling, and evaluation pipelines for benchmarking computational mutant protein structure prediction methods against experimental X-ray crystal structures from the RCSB Protein Data Bank (PDB).

Dataset Overview

• Size: 31 paired wild-type (WT) and single-site mutant (MT) X-ray crystal structures spanning 31 unique UniProt proteins (chain lengths: 65–348 residues; mean = 173.0).
• Selection Criteria: High-resolution X-ray structures matched by UniProt accession, filtered for identical chain length, exact single-residue amino acid substitution (Hamming distance = 1), and complete backbone geometry around the mutation site.

Benchmarked Methods

1. WT Baseline: Direct superposition of the experimental WT crystal structure onto the experimental MT crystal structure.
2. FASPR: Fixed-backbone side-chain rotamer optimization using the Dunbrack library.
3. MODELLER (v10.9): Template-based comparative modeling via satisfaction of spatial restraints (AutoModel).
4. AlphaFold 3: Sequence-based deep-learning structure prediction (seed=42, top-ranked model_0).
5. OpenMM MD: All-atom AMBER14 + OBC2 implicit-solvent energy minimization (1,000 steps) and 50 ps Langevin molecular dynamics (300 K).

Repository Contents

• Mutant_Benchmark_Pipeline.ipynb — Complete Google Colab notebook for RCSB PDB querying, sequence-alignment filtering, FASPR/MODELLER/OpenMM execution, and RMSD evaluation.
• FINAL_benchmark_dataset.csv — Curated metadata for all 31 WT–MT pairs.
• benchmark_results_summary.csv — Per-protein and per-method Global Cα-RMSD, Local 5 Å Pocket RMSD, and Mutated Residue RMSD scores.
• benchmark_comparison.png — Summary visualization comparing prediction accuracy across all five benchmarks.

Data Availability

All cleaned experimental PDB structures (pdb_clean/) and all 124 predicted mutant models across AlphaFold 3, FASPR, MODELLER, and OpenMM MD are archived on Zenodo: https://doi.org/10.5281/zenodo.<your-zenodo-id>
