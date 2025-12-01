## IMDb Sentiment Analysis (Classical ML)

A Kaggle-style workflow that trains TF–IDF + classical machine-learning models (Logistic Regression, Multinomial Naive Bayes, soft-voting ensemble) on the `IMDB Dataset` (50k movie reviews). The best model in this notebook reaches roughly **90.8 % test accuracy** with balanced precision/recall.

**Project highlights**
- Deterministic preprocessing pipeline (HTML/URL stripping, punctuation & digit removal, lemmatization, stop-word pruning).
- High-dimensional TF–IDF (50k features, 1–3 n-grams) plus chi² feature selection to keep the signal strong.
- Model comparison with grid-searched logistic regression, multinomial naive Bayes, and a soft-voting ensemble.
- Fully reproducible via `requirements.txt` and a single notebook—ideal for sharing or demoing on Kaggle/Colab.

---

### Dataset
- Source: [IMDb Movie Reviews (50k)](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)
- Fields: `review` (text), `sentiment` (`positive`/`negative`)
- Place the extracted CSV at a convenient path (e.g., `data/IMDB Dataset.csv`) and update the notebook’s `data_path` variable if needed.

### Requirements
| Tool | Recommended version |
| --- | --- |
| Python | 3.9+ |
| pip / venv | latest |
| JupyterLab or Notebook | latest |

Python dependencies are pinned in `requirements.txt`, so the quickest setup is:
```
pip install -r requirements.txt
```
The notebook downloads no data on its own, so ensure the dataset and NLTK corpora (stopwords, wordnet) are present. You can pre-download them once via:
```python
import nltk
nltk.download("stopwords")
nltk.download("wordnet")
```

If you run inside Kaggle notebooks, remove the custom `nltk.data.path.append` line or adjust it to Kaggle’s default `/kaggle/working`.

### Local Setup
1. Clone the repo and move into it
   ```
   git clone <your-repo-url>.git
   cd sentiment-analysis
   ```
2. Create and activate a virtual environment
   ```
   python -m venv .venv
   .\.venv\Scripts\activate   # Windows
   source .venv/bin/activate  # macOS/Linux
   ```
3. Install dependencies with `pip install -r requirements.txt`.
4. Download the Kaggle dataset, unzip it locally (recommended path: `data/IMDB Dataset.csv` which is ignored by git), and adjust `data_path` in the notebook to point to that folder.
5. (Optional) Cache NLTK resources if you have no internet access during execution.
6. Launch Jupyter
   ```
   jupyter notebook
   ```
7. Open `imdb-sentiment-analysis-with-classical-ml-90-7.ipynb` and run the cells top-to-bottom. Training uses TF–IDF with up to 50k features, so expect a few minutes on CPU.

### Reproducibility checklist
- [ ] `requirements.txt` installed in a fresh virtual environment
- [ ] Kaggle dataset copied locally and `data_path` updated
- [ ] `stopwords` and `wordnet` downloaded via `nltk.download`
- [ ] Notebook executed sequentially without skipping cells
- [ ] Notebook committed without the dataset (see `.gitignore`)

### Evaluation Snapshot
| Model | Test accuracy |
| --- | --- |
| Logistic Regression (SAGA, C=5) | 0.9068 |
| Multinomial NB (alpha=0.1) | 0.8877 |
| Soft Voting Ensemble (LR + NB) | **0.9075** |

The notebook prints precision/recall/F1 plus the full classification report.

### Repository Layout
```
.gitignore
PUBLISHING.md
README.md
imdb-sentiment-analysis-with-classical-ml-90-7.ipynb
requirements.txt
```

### Troubleshooting
- **NLTK stopwords not found:** run the download snippet above or set `nltk.data.path` to wherever the corpora are stored.
- **Large TF–IDF matrices cause MemoryError:** reduce `max_features`, shrink n-gram range to `(1,2)`, or run on a machine with >8 GB RAM.
- **Slow grid searches:** set `n_jobs` to a smaller number, or predefine tuned hyperparameters and skip `GridSearchCV`.

### Next Steps / Ideas
- Export the best model and TF–IDF pipeline via `joblib` for inference scripts.
- Split the workflow into reusable Python modules and a CLI instead of a single notebook.
- Track experiments/configs with MLflow or Weights & Biases.
- Add unit tests for text-cleaning utilities.
- Provide a lightweight inference API or Streamlit demo for interactive predictions.

---

Feel free to open issues or pull requests if you extend the analysis!

