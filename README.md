Markdown
# 🧬 Osteopetrosis Mutation Detection Pipeline (Chromosome 8)

## 📌 Project Overview
This repository contains a comprehensive bioinformatics pipeline developed to identify the genetic cause of **Osteopetrosis** (an autosomal recessive bone density disorder) in a clinical trio (Father, Mother, and Proband) using Whole Exome Sequencing (WES) data. 

The pipeline focuses on **Chromosome 8**, processing raw FASTQ files through alignment, variant calling, filtering, and functional annotation to pinpoint the causal pathogenic variant.

**Key Discovery:** Successful identification of a homozygous high-impact nonsense mutation (Stop Gained) in the **CA2** (Carbonic Anhydrase II) gene.

---

## 🛠️ Tools & Dependencies
The pipeline relies on the following standard bioinformatics tools:
* **FastQC & MultiQC:** Quality assessment.
* **Trimmomatic:** Read trimming and adapter removal.
* **BWA-MEM:** Sequence alignment.
* **Samtools:** BAM processing (sorting, indexing, markdup).
* **BCFTools:** Variant calling and filtering.
* **SnpEff:** Variant annotation (using `hg19` database).
* **IGV:** Visual validation.

---

## 🚀 Pipeline Architecture & Usage

### 1. Data Preparation & QC
```bash
# Quality Control
fastqc 00_raw_data/*.fq.gz -o 02_fastqc_raw/ -t 4

# Trimming
trimmomatic PE -threads 4 ../00_raw_data/sample_R1.fq.gz ../00_raw_data/sample_R2.fq.gz \
    R1_paired.fq.gz R1_unpaired.fq.gz R2_paired.fq.gz R2_unpaired.fq.gz \
    LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
2. Alignment & Processing
Bash
# Mapping
bwa mem -t 4 reference/hg19_chr8.fa R1_paired.fq.gz R2_paired.fq.gz | samtools sort -o sample.sorted.bam

# Mark Duplicates
samtools markdup -r sample.coord_sorted.bam sample.dedup.bam
3. Variant Calling & Annotation
Bash
# Call Variants
bcftools mpileup -f reference/hg19_chr8.fa *.bam | bcftools call -mv -Oz -o trio.vcf.gz

# Annotate with SnpEff
snpEff ann hg19 trio.candidates.vcf > trio.annotated.vcf
🔬 Results: Causal Variant Found
A pathogenic variant was identified matching the clinical phenotype:

Gene: CA2 (Carbonic Anhydrase II)

Location: chr8:86385980

Mutation Type: stop_gained (Nonsense)

Protein Impact: p.Trp97*

Inheritance: Autosomal Recessive (Proband 1/1, Parents 0/1).

👨‍💻 Author
Mohamed - Bioinformatician & Molecular Biologist.


---

### للتذكرة بالخطوات بعد اللصق:
1. دوس **`Ctrl + O`** ثم **`Enter`** (عشان تحفظ).
2. دوس **`Ctrl + X`** (عشان تخرج).
3. كمل باقي أوامر الـ **Git** اللي اتفقنا عليها.

**بالتوفيق يا بطل، مستني اللينك بتاع الـ Repo أول ما يترفع!**
