# Earthquake Data Analysis Dashboard

A Python-based web application developed for CST1510 CW2 at Middlesex University Dubai.

The application allows registered users to explore, analyse and manage earthquake data through an interactive Streamlit dashboard. It also includes an AI-powered assistant that answers questions about the dataset.

## Project Links

- **GitHub Repository:** https://github.com/rushdtariq6-cmyk/CST1510_CW2
- **Live Streamlit App:** https://cst1510cw2-nxi39ufgdbwx6byvdepk8k.streamlit.app/


## Features

- Earthquake data collection through the USGS public API.
- User registration and login.
- Secure password hashing using bcrypt.
- SQLite database storage.
- Data searching and sorting.
- Earthquake magnitude filtering.
- Interactive charts and statistics.
- Adding, editing and deleting earthquake records.
- AI-powered assistant for asking questions about the dataset.
- 11 automated tests using pytest.

## Data Source

Earthquake data is collected from the USGS Earthquake API.

[USGS Earthquake API](https://earthquake.usgs.gov/fdsnws/event/1/query)

The application retrieves up to 500 earthquake records with a minimum magnitude of 2.5.

## Technologies Used

- Python
- Streamlit
- Pandas
- SQLite
- bcrypt
- Requests
- OpenAI Python library
- Groq API
- pytest

## Installation and Usage

Install the required libraries:

```powershell
python -m pip install -r requirements.txt
```

Fetch the earthquake dataset:

```powershell
python fetch_data.py
```

Initialise the database:

```powershell
python load_data.py
```

Launch the application:

```powershell
streamlit run main.py
```

To use the Ask AI page, create `.streamlit/secrets.toml` using `.streamlit/secrets.toml.example` and add your Groq API key.

Never upload your real API key to GitHub.

## Project Structure

| File or folder | Purpose |
|---|---|
| `main.py` | Registration and login page |
| `fetch_data.py` | Collects earthquake data from the API |
| `load_data.py` | Initialises and loads the SQLite database |
| `app_model/` | Database, authentication, records, session and AI functionality |
| `pages/` | Data, Dashboard, Manage and Ask AI pages |
| `DATA/` | Raw earthquake dataset and local database |
| `tests/` | Automated project tests |
| `requirements.txt` | Required Python libraries |
| `README.md` | Project documentation |

## Testing

Automated tests are run using:

```powershell
python -m pytest
```

Latest test results:

**11 passed, 0 failed.**

The tests cover user registration, login, password security, database operations, searching, data summaries and AI functionality.

## Security

- Passwords are securely hashed using bcrypt.
- API credentials are stored in a private `.streamlit/secrets.toml` file.
- Sensitive credentials and the local SQLite database are excluded from GitHub using `.gitignore`.
- The AI assistant receives a summary of the dataset rather than direct access to the database.

## AI Assistant

The application includes an AI assistant powered by the Groq API. Users can ask questions about earthquake records, average magnitude and other information available in the dataset.

The assistant uses the OpenAI Python library to communicate with the Groq API.

## Future Improvements

- Additional earthquake data visualisations.
- More advanced data filtering options.
- Improved user access controls.
- Additional AI assistant functionality.

## Author

**Rushd Tariq**

Cyber Security and Digital Forensics  
Year 1 – Middlesex University Dubai

**Module:** CST1510 – Coursework 2

**Module:** CST1510 – Coursework 2
