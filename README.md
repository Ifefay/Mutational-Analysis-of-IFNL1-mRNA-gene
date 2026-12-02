# Mutational-Analysis-of-IFNL1-mRNA-gene
Performed a comprehensive mutational analysis of the IFNL1 gene to identify and categorise novel single-nucleotide polymorphisms (SNPs). Developed a robust Python pipeline for data preprocessing, sequence alignment, and variant calling. 
# 🧬 Mutational Analysis of the *IFNL1* mRNA Gene

> A bioinformatics analysis of mutations in **IFNL1 (Interferon Lambda 1, also known as IL-29)**, a key antiviral gene in the type III interferon pathway.

---

## 📖 Overview

*IFNL1* encodes interferon lambda 1, a cytokine that helps the body defend against viral infection. It signals through the IL-28 receptor and is part of the type III interferon family. Changes in the gene's mRNA sequence could affect how the protein is made or how well it works.

This project examines **[WHAT YOU DID: e.g. identifies and compares mutations in the IFNL1 mRNA sequence and predicts their effect on the protein]**.

**Key questions this project answers:**
- Which mutations are present in the *IFNL1* mRNA sequence?
- Are they silent, missense, or nonsense changes?
- How might they affect the resulting protein?

---

## 🔬 Background

| | |
|---|---|
| **Gene** | IFNL1 (IL-29) |
| **Chromosome** | 19q13.2 |
| **NCBI Gene ID** | 282618 |
| **RefSeq mRNA** | NM_172140 |
| **Protein** | Interferon lambda 1 (UniProt: Q8IU54) |
| **Pathway** | Type III interferon signaling |

---

## 📂 Repository Structure

```
├── data/          # Input sequences (FASTA / GenBank files)
├── scripts/       # Analysis code
├── results/       # Output tables, alignments, figures
├── README.md
└── LICENSE
```
<!-- Edit this to match your real folders -->

---

## ⚙️ Methods

1. **Sequence retrieval**: reference *IFNL1* mRNA obtained from NCBI
2. **Alignment**: sequences compared to the reference using **[tool, e.g. BLAST / Clustal Omega / MEGA]**
3. **Mutation identification**: substitutions, insertions and deletions located and classified
4. **Translation**: sequences translated to compare protein-level effects
5. **Interpretation**: impact of each mutation assessed

---

## 📊 Results

*Add your main findings here. Even a short summary table makes a big difference:*

| Position | Reference | Mutation | Type | Effect |
|---|---|---|---|---|
| _e.g. 123_ | _A_ | _G_ | _Missense_ | _Ile → Val_ |

![Alignment or figure](results/your-figure.png)

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/Ifefay/Mutational-Analysis-of-IFNL1-mRNA-gene.git
cd Mutational-Analysis-of-IFNL1-mRNA-gene

# Install dependencies (edit to match your project)
pip install -r requirements.txt

# Run the analysis
python scripts/your_script.py
```

---

## 🛠️ Tools & Technologies

- **Language:** _Python / R_
- **Libraries:** _Biopython, pandas, matplotlib_
- **Databases:** NCBI Gene, GenBank, UniProt
- **Alignment:** _BLAST / Clustal Omega_

---

## 📚 References

- NCBI Gene: IFNL1, Gene ID 282618
- UniProt: Q8IU54
- *Add any papers you used*

---

## 👤 Author

**Ifefay**
GitHub: [@Ifefay](https://github.com/Ifefay)

---

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
