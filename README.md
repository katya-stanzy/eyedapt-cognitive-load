# Eye-Tracking and Physiological Signals for Cognitive Load Classification

A replication and extension study based on:

> Szczepaniak, D., Harvey, M., & Deligianni, F. (2026). Your Eyes Controlled 
> the Game: Real-Time Cognitive Training Adaptation based on Eye-Tracking and 
> Physiological Data in Virtual Reality. arXiv:2512.17882

## Dataset

This study uses the EyeDAPT dataset, publicly available at:  
[OSF — EyeDAPT Dataset](https://osf.io/vjsnf/overview)

Download the following files and place them in the root directory 
before running the notebook:

- `real_time_data.csv`
- `combined_experiment_data.csv`

The remaining dataset files (`offline_data.csv`, `offline_data_scores.csv`, 
`nasa_tlx_old.csv`) are not used in this analysis but are part of the 
full EyeDAPT release.

## Viewing the Results

No installation is required to read the analysis:

- **GitHub** — the notebook renders directly in the browser with all 
  outputs, figures, and commentary visible
- **HTML version** — open `notebook_exported.html` in any browser for the clean, code-free report format
- **PDF version** — can be printed (25 pages)

## Running the Notebook

### Requirements

Python 3.12 with the packages listed in `requirements.txt`:
```bash
pip install -r requirements.txt
```

PyTorch with CUDA support must be installed separately:
```bash
pip install torch torchvision torchaudio \
    --index-url https://download.pytorch.org/whl/cu121
```

### Steps

1. Download the dataset from OSF (link above)
2. Place `real_time_data.csv` and `combined_experiment_data.csv` 
   in the root directory
3. Open the notebook and run Kernel → Restart & Run All

Expected runtime: approximately 45–60 minutes on CPU, 
15–20 minutes with a CUDA-capable GPU.

## Repository Structure
```
├── README.md
├── requirements.txt
├── notebook.ipynb              ← full analysis with saved outputs
├── notebook_exported.html      ← code-free report for non-technical readers
└── figures/
    ├── confusion_matrix.png
    ├── confusion_matrix_bilstm.png
    ├── confusion_matrix_cnn_features.png
    ├── confusion_matrix_temporal.png
    ├── confusion_matrix_bilstm28_temporal.png
    └── confusion_matrix_final_bilstm.png
```

## Citation

If you use this notebook or build on this analysis, please cite the 
original publication:
```
@article{szczepaniak2026eyes,
  title={Your Eyes Controlled the Game: Real-Time Cognitive Training 
         Adaptation based on Eye-Tracking and Physiological Data in 
         Virtual Reality},
  author={Szczepaniak, Dominik and Harvey, Monika and Deligianni, Fani},
  journal={arXiv preprint arXiv:2512.17882},
  year={2026}
}
```

## Author

Ekaterina Stansfield, PhD  
Research Fellow, Universität Wien  
ORCID: 0000-0001-8548-0995