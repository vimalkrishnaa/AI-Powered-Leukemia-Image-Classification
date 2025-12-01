# Leukemia Image Classifier (Streamlit)

Simple CNN for 3-class leukemia image classification (L1, L2, L3). Train with TensorFlow, serve via Streamlit.

## Local run
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
streamlit run streamlit_app.py
```

## Streamlit Community Cloud
1. Push this repo to GitHub.
2. Go to https://share.streamlit.io → New app.
3. Repo: YOUR_USER/leukemia-streamlit-classifier, Branch: main
4. Main file: `streamlit_app.py`
5. (Optional) Environment variables:
   - `MODEL_PATH=model2.keras`
   - `LABELS_PATH=labels.txt`
   - `IMG_SIZE=224`
6. Deploy and test.

## Train a model
```powershell
python train.py  # uses MyData/L1,L2,L3; writes model2.keras and labels.txt
```

## Layout
- `train.py` – training pipeline
- `streamlit_app.py` – Streamlit UI
- `main.py` – FastAPI API (optional)
- `requirements.txt` – dependencies
- `model2.keras`, `labels.txt` – trained model + labels

Notes: Keep `MyData/` out of git (see `.gitignore`).

## Detailed Implementation

### Purpose and scope
The system learns to recognize categories of medical images and provides predictions through an interactive interface and an optional programmatic endpoint. The focus is on a clear, end‑to‑end pipeline that is easy to run and deploy.

### Data preparation
- Images are arranged in separate folders based on their category. The training script automatically discovers these categories from the folder names.
- The dataset is split into two parts: one used to teach the model and another used to check how well it generalizes to unseen images.
- All images are standardized to a consistent format suitable for training, and the pipeline groups them into manageable batches. Data loading is optimized to overlap preparation with model execution.

### Preprocessing and augmentation
- During training, images are lightly varied to simulate natural differences (such as flips, minor rotations, and zooms). This helps the model become more robust and reduces overfitting.
- Pixel values are scaled to a uniform range so the model sees inputs on a consistent scale.

### Model design
- The model follows a common vision pattern: it first extracts visual features through multiple stages, progressively condensing spatial information while keeping salient patterns.
- After extracting features, the representation is flattened and passed through a small classifier that maps features to the target categories.
- The final output is a probability distribution over the categories, enabling both a best guess and a confidence score.

### Training procedure
- The model is trained on the training portion of the dataset while performance is monitored on the held‑out portion.
- Training stops automatically when further progress on the held‑out portion stalls, and the best version of the model is retained to avoid overfitting.
- Training feedback includes progress metrics so improvements can be observed across iterations.

### Saved artifacts
- After training, the model is saved to a portable file that can be loaded for inference without retraining.
- A separate text file records the exact list of category names discovered from the data folders. This ensures predictions align with the original category order.

### Inference and serving
- An interactive web interface allows users to upload an image and receive an immediate prediction with a confidence score.
- For programmatic use, an optional lightweight service can load the same model and return predictions over a simple HTTP request.

### Evaluation approach
- The validation split offers a quick view of how well the model generalizes. For deeper analysis, you can compute per‑class performance, confusion matrices, and error examples after training using the saved model and validation data.

### Reproducibility and configuration
- The data split is deterministic given a fixed random seed inside the pipeline.
- The training script accepts configuration through standard mechanisms so you can adjust image handling, training duration, and output locations without changing code.

### Limitations and extensions
- The baseline model is intentionally compact for simplicity and speed; accuracy can be improved by using more data, stronger augmentations, or a pre‑trained backbone from a larger image model.
- Additional production features (such as monitoring, versioning, or hardware acceleration) can be layered on top without changing the core pipeline.

### Quick commands
- Create and activate a virtual environment (Windows PowerShell):
  ```powershell
  python -m venv .venv
  .\.venv\Scripts\Activate.ps1
  pip install -r requirements.txt
  ```
- Train with defaults:
  ```powershell
  python train.py
  ```
- Run Streamlit app:
  ```powershell
  streamlit run streamlit_app.py
  ```