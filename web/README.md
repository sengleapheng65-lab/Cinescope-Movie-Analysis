# CineScope web interface

From the project root, generate sample data and serve the site:

```bash
python -m src.data_collection --sample
python -m http.server 8000
```

Open <http://localhost:8000/web/>. The server uses the API-generated `data/live_movies.csv` when available and otherwise uses the tracked sample dataset at `data/movies.csv`.
