# COVID Data Explorer

A Streamlit web app where users register, log in and explore COVID-19 figures by country. They can search and chart the data, edit it and ask an AI questions about it.

**Data:** the [disease.sh API](https://disease.sh/v3/covid-19/countries)

## Run it

```
python -m pip install -r requirements.txt
python fetch_data.py        # get the data from the API
python load_data.py         # put it in the database
streamlit run main.py       # start the app
```

To use the Ask AI page, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and put your key in it (never upload that file).

## Tests

```
python -m pytest
```

## What is in it

| File | Job |
|---|---|
| `fetch_data.py` | gets the data from the API |
| `load_data.py` | copies it into the database |
| `main.py`, `pages/` | the Streamlit app |
| `app_model/` | database, users, data, login state and AI |
| `tests/` | automatic checks |