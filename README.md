
# Earthquake Data Dashboard

This project is a web-based earthquake data dashboard built using Python and Streamlit. It allows users to register, log in, view and manage earthquake records, explore charts and ask an AI assistant questions about the dataset.

**Data:** The data comes from the [USGS Earthquake API](https://earthquake.usgs.gov/fdsnws/event/1/query). The project retrieves up to 500 earthquake records with a minimum magnitude of 2.5.

## Run it

```powershell
python -m pip install -r requirements.txt
python fetch_data.py
python load_data.py
streamlit run main.py
```

To use the Ask AI page, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and add your API key. Never upload the real `secrets.toml` file to GitHub.

## What is in it

| File | Job |
|---|---|
| `fetch_data.py` | Gets earthquake data from the USGS API. |
| `load_data.py` | Loads the data into the SQLite database. |
| `main.py` | Runs the main Streamlit application and login page. |
| `pages/` | Contains the Data, Dashboard, Manage and Ask AI pages. |
| `app_model/` | Contains the database, user, records, session and AI code. |
| `tests/` | Contains automated project tests. |
| `DATA/raw.csv` | Stores the downloaded earthquake data. |
| `requirements.txt` | Lists the Python packages needed for the project. |
