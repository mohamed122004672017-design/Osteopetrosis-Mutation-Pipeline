# 🧬 Osteopetrosis Mutation Analysis Pipeline

**Researcher:** Mohamed  
**Supervision & Data Provider:** Dr. Mohammed E. El-Asrag  
**Institution:** Aston University, UK 🇬🇧

---

## 🤝 Acknowledgements
Special thanks to **Dr. Mohammed E. El-Asrag** (Aston University) for providing the authentic Whole Exome Sequencing (WES) data and for his continuous scientific guidance. This project is a practical application of the clinical cases and datasets provided by his research.

---

## 📊 Key Results & Statistics

### 1. Variant Discovery Metrics
- **Total SNPs identified:** 6,010 (Post-filtration).
- **Primary Tool:** bcftools stats (See `09_reports/variant_stats.txt`).

### 2. Structural Impact of p.Trp97*
The identified mutation in the **CA2** gene is a **Nonsense Mutation** (Stop Gained).
- **Truncation:** The protein is shortened from 260 to 96 amino acids.
- **Consequence:** Complete loss of the catalytic domain and zinc-binding stability.

![Protein Impact](./09_reports/figures/ca2_mutation_impact.png)

## 📁 Repository Structure (Verified)
- `/scripts`: Bash scripts for BWA, Samtools, and bcftools.
- `/07_vcf`: Contains trio.filtered.vcf.gz and trio.annotated.vcf.
- `/09_reports`: Alignment and variant statistics.
- `/11_structural_models`: CA2_WT.pdb used for molecular modeling.
