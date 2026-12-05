<div align="center">
   
   # 📊 GDP Dashboard

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-App-e11d2e?style=for-the-badge&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data-150458?style=for-the-badge&logo=pandas&logoColor=white)

A simple interactive dashboard built with **Streamlit** that lets you explore the
**GDP (Gross Domestic Product)** of different countries over time.

You pick a range of years and one or more countries, and the app shows a line chart
and GDP figures for the selected countries.

---

<img width="267" height="234" alt="OIP (2)" src="https://github.com/user-attachments/assets/3839606b-29f7-4404-9afd-7b3c3270570b" />


## Features

- Select a range of years with a slider
- Select one or more countries from a list
- Line chart of GDP over the chosen years
- GDP values for the first and last year, with the growth between them

---

## Project structure

```
gdp-dashboard/
├── streamlit_app.py        # The dashboard app
├── data/
│   └── gdp_data.csv        # GDP data
├── requirements.txt        # Python libraries needed
└── README.md
```

> If your file names are different (for example `app.py` instead of
> `streamlit_app.py`), change them here and in the commands below.

---

## How to run locally

1. Clone this repository and open a terminal in the project folder:

   ```bash
   git clone https://github.com/manoj22-jd/gdp-dashboard.git
   cd gdp-dashboard
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   # source venv/bin/activate   # macOS / Linux
   ```

3. Install the libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Start the app:

   ```bash
   python -m streamlit run streamlit_app.py
   ```

5. The app opens at `http://localhost:8501`.

---

## Tech stack

- Python 3.11
- Streamlit
- Pandas
- Data file: `data/gdp_data.csv`

---

## Data

GDP figures are read from `data/gdp_data.csv`. If you use World Bank data, credit
the source here with the download date.

---

## Author

**Manoj** — [GitHub](https://github.com/manoj22-jd)
