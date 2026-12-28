# BaitCheck AI
Binary SMS fraud detector (0 legitimate, 1 fraudulent).

## Pipeline
TF-IDF (with custom text cleaning) and a classifier in one scikit-learn `Pipeline`. `GridSearchCV` with grouped, stratified cross-validation tunes four models. The best is chosen by CV F1 on the training split, then checked on a held-out 25% test split. Results and best parameters are in `models/metrics.json`.

## Data and limitations
SMS Phishing Dataset (Mishra & Soni), https://data.mendeley.com/datasets/f45bkkt8pr . Ham = 0, smishing = 1, spam is excluded.
English only. Scores on this dataset do not show accuracy on new or local (e.g. Pakistani) scams.

## Run (Python 3.12)
    pip install -r requirements.txt
    python train_model.py
    streamlit run app.py

## Deploy
1. On github.com create a repository, choose "uploading an existing file", drag in the contents of this folder (include `models/` and `.streamlit/`), commit.
2. Sign in at https://share.streamlit.io with GitHub and choose Create app.
3. Select the repository, branch `main`, file `app.py`; under Advanced settings pick Python 3.12; Deploy.
4. Your public address is shown as `https://<name>.streamlit.app`.
