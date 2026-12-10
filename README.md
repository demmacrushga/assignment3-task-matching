# Assignment 3: User–Task Matching

Matches users to tasks by comparing a user's skills with a task description. It scores every user–task pair with two methods and compares the results:

- **TF-IDF** with cosine similarity (scikit-learn)
- **Sentence embeddings** with cosine similarity (`all-MiniLM-L6-v2`, sentence-transformers)

## What it does
1. Builds sample datasets: 5 users with skill lists and 6 task descriptions.
2. Preprocesses the text (lowercasing, regex cleaning).
3. Extracts the top TF-IDF keywords for a user and a task.
4. Computes a match score for every user–task pair and finds the best task per user.
5. Saves the score matrices as CSV files.

## Files
| File | Purpose |
|---|---|
| `assignment_3.py` | Main script: data, preprocessing, scoring |
| `assignment3_users.csv` / `assignment3_tasks.csv` | Sample input data |
| `assignment3_match_scores_user_task_tfidf.csv` | Output scores using TF-IDF |
| `assignment3_match_scores_user_task_embeddings.csv` | Output scores using embeddings |
| `react-app/` | React + TypeScript (Vite) front-end |

## Run the Python script
```bash
pip install pandas numpy scikit-learn sentence-transformers
python assignment_3.py
```
The first run downloads the embedding model, which can take a minute.

## Run the front-end
```bash
cd react-app
npm install
npm run dev
```

## Tech
Python, pandas, NumPy, scikit-learn, sentence-transformers, React, TypeScript, Vite, Bootstrap
