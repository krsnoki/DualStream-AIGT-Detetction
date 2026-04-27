# DualStream-AIGT-Detetction
An incremental work on SeqXGPT AIGT detection model, focusing on sequence level AI generated text detection. Enhancing it with RoBERTa's semantic understanding.

# Dual-Stream SeqXGPT — Patch Cells

The existing pipeline (feature extraction, BMES labels, `BMESDataset`, `prepare_records`) is **unchanged**.
We only replace the model class and add a semantic branch.

## What changes in SeqXGPT is: 
| Component | Original | Dual-Stream |
|---|---|---|
| Input | log-probs only (B,T,4) | log-probs + raw text |
| `BMESDataset` | unchanged | add `text` field to batch |
| Model | `ModelWiseTransformerClassifier` | `DualStreamSeqXGPT` |
| Training loop | unchanged | unchanged (same signatures) |
