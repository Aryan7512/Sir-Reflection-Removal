## Single-Image Reflection Removal (Jupyter Notebook)

This repository contains a self-contained Jupyter Notebook for single-image reflection removal, with dataset utilities for SIR2-style data including Postcard, SolidObject, and Wildscene. The primary entry point is the notebook:

- `Yet_another_copy_of_reflection_removal.ipynb`

### What this notebook includes
- **Data handling**: Helpers to locate and pair mixture/background/reflection images for SIR2-like datasets (Postcard, SolidObject, Wildscene)
- **Preprocessing**: Image resizing, loading, and sanity checks
- **Experiment cells**: Iterative, cell-based workflow for reflection removal experiments
- **Visualization**: Quick inspection utilities for inputs/outputs

### Repo structure
- `Yet_another_copy_of_reflection_removal.ipynb` — main notebook
- `requirements.txt` — Python dependencies for running the notebook
- `.gitignore` — ignores Python, Jupyter, macOS, and environment artifacts

---

## Getting Started

### 1) Prerequisites
- Python 3.9+ recommended
- Optional: CUDA-capable GPU if you plan to use PyTorch with GPU

### 2) Create and activate a virtual environment (recommended)
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3) Install dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4) Launch Jupyter and open the notebook
```bash
jupyter notebook
```
Then open `Yet_another_copy_of_reflection_removal.ipynb` from the browser UI.

---

## Datasets
The notebook references SIR2-like datasets and includes dataset-specific parsing utilities for:
- Postcard Dataset
- SolidObjectDataset
- Wildscene

You may need to update dataset base paths inside the notebook (e.g., a variable like `BASE`) to point to where you store the datasets. A typical structure might look like:
```bash
/path/to/datasets/
  Postcard Dataset/
  SolidObjectDataset/
  Wildscene/
```

If you are using Google Drive or a cloud mount, set `BASE` accordingly in the notebook before running the dataset cells.

---

## Running the Notebook
1. Update any path constants in the first configuration cells (e.g., `BASE`, image sizes).
2. Run cells in order from top to bottom.
3. Use the visualization cells to verify that mixture/background/reflection triplets are discovered and aligned as expected.

Tip: If you encounter missing files or unmatched triplets, re-check your directory names and file naming conventions. The notebook includes regex-based matching for SIR2-like layouts.

---

## Training Configuration
```
Image Size: (256, 256)
Batch Size: 8
Epochs: 75
Training Samples: 288
Validation Samples: 36
Test Samples: 37
```

## Results

### Validation Set
```
Best Val Loss: 4.2329
Best Val PSNR: 27.06 dB
Best Val SSIM: 0.9207

Average Val Loss: 5.1779
Average Val PSNR: 24.74 dB
Average Val SSIM: 0.8880

Final Epoch Val Loss: 4.2363
Final Epoch Val PSNR: 26.64 dB
Final Epoch Val SSIM: 0.9207
```

### Test Set (All Samples)
```
Test Background PSNR: 27.82 ± 3.33 dB
Test Background SSIM: 0.9344 ± 0.0390
Test Reflection PSNR: 25.71 ± 5.15 dB
Total Test Samples: 37
```

The notebook also includes dataset discovery summaries and visual samples of Mixture (input), Background (target), and Reflection, along with training curves (loss, PSNR, SSIM) for both background and reflection outputs.

---

## Troubleshooting
- If imports fail, ensure your virtual environment is active and `pip install -r requirements.txt` completed without errors.
- For OpenCV GUI errors in headless environments, prefer Matplotlib-based visualization inside the notebook rather than `cv2.imshow`.
- If running on GPU with PyTorch, verify that your CUDA toolkit and PyTorch build are compatible.

---

## How to Push This Project to GitHub

### One-time (create a new repo)
```bash
git init
git add .
git commit -m "Initial commit: reflection removal notebook"
git branch -M main
git remote add origin <YOUR_GITHUB_REPO_URL>
git push -u origin main
```

### Subsequent updates
```bash
git add -A
git commit -m "Update notebook and docs"
git push
```

Replace `<YOUR_GITHUB_REPO_URL>` with the HTTPS URL of your GitHub repository (e.g., `https://github.com/<user>/<repo>.git`).

---

## License
No license is included by default. If you plan to open source this project, consider adding a license (for example, MIT) as a `LICENSE` file at the repo root.

---

## Acknowledgments
This notebook references common conventions from SIR2-style reflection removal datasets (Postcard, SolidObject, Wildscene). Please credit the original dataset authors if you use their data.


