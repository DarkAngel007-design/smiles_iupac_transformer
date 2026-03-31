# SMILES ↔ IUPAC Translation using Transformers

##  Overview

This repository contains a baseline implementation of a **Transformer-based sequence-to-sequence model** for translating between:

- **SMILES (Simplified Molecular Input Line Entry System)**
- **IUPAC chemical nomenclature**

This work serves as the foundation for a larger project focused on building a **chemically-aware translation system integrated into DeepChem**.

---

##  Key Features

- Transformer-based Seq2Seq model (PyTorch)
- SentencePiece BPE tokenizer for IUPAC
- Character-level tokenization for SMILES
- Dataset preprocessing with RDKit validation
- Beam search decoding for inference
- Mixed precision training (FP16)
- Gradient clipping for stability

---

## 📊 Dataset

Dataset:  
https://www.kaggle.com/datasets/swapnilgarg007/smiles-iupacpubchem-1-million

### Preprocessing Steps

- Removed duplicate entries  
- Filtered invalid SMILES using RDKit  
- Train / Validation / Test split (80/10/10)  
- Subsampled dataset (~50k samples) for training  

---

##  Download Instructions

```bash
pip install kaggle
kaggle datasets download -d swapnilgarg007/smiles-iupacpubchem-1-million
unzip smiles-iupacpubchem-1-million.zip -d smiles_data
