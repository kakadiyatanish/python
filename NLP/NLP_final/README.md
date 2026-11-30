# NLP Practical Exam — Set A

## Project
Movie-review sentiment analysis and SMS text preprocessing using NLP.

## Steps covered
1. SMS exploration, RegEx, preprocessing, stemming/lemmatization and word frequency.
2. Bag-of-Words, TF-IDF and N-Grams.
3. Word2Vec CBoW and Skip-gram with PCA visualization.
4. Sentiment classification using BoW, TF-IDF, TF-IDF N-Grams and averaged Word2Vec.
5. Heuristic vs VADER vs ML comparison and POS tagging.
6. Streamlit sentiment app.
7. Results, reflection and submission documentation.

## Datasets
- SMS Spam Collection: https://archive.ics.uci.edu/dataset/228/sms+spam+collection
- IMDb 50K Movie Reviews: https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews

Place `spam.csv` and `IMDB Dataset.csv` beside the notebook before running.

## Install
```bash
pip install -r requirements.txt
```

## Run notebook
Open `NLP_Practical_Exam_SetA.ipynb` in Jupyter and run all cells from top to bottom.

## Run Streamlit app
After the notebook creates `sentiment_pipeline.pkl`, run:
```bash
streamlit run app.py
```

## Results
Run the notebook to generate the actual model metrics and result tables. Do not enter estimated metrics as measured results.

## Deployment
Add your Streamlit Community Cloud URL here after deployment. If deployment is blocked, write: `Deployment blocked — local demo in video`.

## Video
Add your Google Drive or unlisted YouTube video URL here.
