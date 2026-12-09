#  Website Sessions Dashboard ni Mondre Fernandez

This Streamlit dashboard shows how website traffic changes over time and how often sessions include a purchase. Filter by date and device to explore daily traffic, browser usage, and purchase rates.

## Run locally 

Install Python 3.10 or later. In PowerShell, clone the repository and enter the project folder:

```powershell
git clone https://github.com/Symond11/Fernandez_Parquet_ABDMS_ACT.git
cd Fernandez_Parquet_ABDMS_ACT\Fernandez_parquet
```

If you already cloned or downloaded the repository, open PowerShell in its inner `Fernandez_parquet` folder. You should see `app.py` and `requirements.txt` there.

Set up Python dependencies once:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

To start the dashboard, run:

```powershell
.\.venv\Scripts\python.exe -m streamlit run app.py
```

Open the local URL printed in PowerShell if the dashboard does not open automatically. Press `Ctrl+C` in the terminal to stop it.
