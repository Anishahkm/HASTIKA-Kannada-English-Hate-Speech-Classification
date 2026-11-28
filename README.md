# HASTIKA: Kannada-English Code-Mixed Hate Speech Classification

**Paper:** Character-Level TF-IDF and Linear SVM for Hate Speech and Target Identification in Kannada-English Code-Mixed Text

This repository contains the implementation of our participation in the HASTIKA @ ICON 2026 Shared Task.

## Tasks

- **Task A:** Binary hate speech classification (Hate / Non-Hate).
- **Task B:** Multiclass hate target identification (Gender, Political, Religion, Geo-political, Violence, and Others).

## Methodology

The experiments use:

- Text preprocessing
- Word-level TF-IDF features
- Character-level TF-IDF features
- Combined word- and character-level TF-IDF features
- Linear Support Vector Classification (LinearSVC)
- XLM-RoBERTa as an exploratory transformer experiment

## Repository Contents

| File | Description |
|---|---|
| `HASTIKA_TaskA_TaskB_Classification.ipynb` | Implementation notebook for Task A and Task B |

## Experimental Results

The best internal feature representation was character-level TF-IDF with LinearSVC.

| Task | Internal Macro-F1 | Internal Accuracy |
|---|---:|---:|
| Task A | 0.8194 | 0.8194 |
| Task B | 0.5972 | 0.6978 |

These internal results were obtained using a stratified 80:20 train-validation split.

### Official Leaderboard Results

| Task | Rank | Participants | Macro-F1 | Accuracy |
|---|---:|---:|---:|---:|
| Task A | 10 | 30 | 0.803927 | 0.803970 |
| Task B | 20 | 29 | 0.618604 | 0.704545 |

## How to Run

1. Open the notebook `HASTIKA_TaskA_TaskB_Classification.ipynb`.
2. Open it using Google Colab.
3. Upload or mount the required dataset files.
4. Update dataset paths if necessary.
5. Run the notebook cells in sequence.

The dataset files are not included in this repository. Users should obtain the dataset from the official HASTIKA shared task source and follow its usage conditions.

## Citation

If you use this implementation, please cite the original HASTIKA dataset paper:

Kavatagi, S., and Rachh, R. (2025). HASTIKA: hate speech and target identification in Kannada-English code-mixed text. *Language Resources & Evaluation*, 59, 2811–2856.

https://doi.org/10.1007/s10579-025-09836-1

## Authors

- Mazida Hakim Anisha
- Faria Khan
- Sukanta Chakraborty

Department of Computer Science and Engineering  
University of Asia Pacific, Dhaka, Bangladesh.
