# 💳 SpendIQ — Credit Card Spending Analytics Dashboard

An interactive web dashboard that turns raw credit card transaction data into clear, actionable insights on spending behaviour, rewards, and payment risk. Built with **Python, Flask, and Pandas**, with figures presented in Indian Rupee format (₹ K / L / Cr).

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web%20App-black?logo=flask)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## 📌 Overview

Credit card issuers and analysts need to quickly answer questions such as *Where is the money being spent? Which segments carry the most risk? How are cashback and rewards trending?*

**SpendIQ** loads a transaction dataset from Excel, cleans and standardises it, and serves a filterable dashboard with KPI cards, charts, and a searchable transaction table, all updating dynamically based on the selected filters.

## ✨ Key Features

- **KPI summary cards**: Total transactions, total spend, average and highest transaction, total cashback, reward points, high-risk count, and overdue payments.
- **Dynamic multi-filter system**: Slice data by Category, City, Card Type, Payment Channel, Risk Flag, Gender, and Payment Status.
- **Keyword search**: Search across Transaction ID, Customer ID, Merchant, Category, City, and more.
- **Rich visual analytics**:
  - Monthly trend of spend, transactions, and cashback
  - Spend by category, city, card type, and payment channel
  - Risk distribution (Low / Medium / High)
  - Gender split and weekday spending pattern
- **Category insights table**: Top categories ranked by spend, transaction count, and average ticket size.
- **Recent transactions view**: Latest 150 records for the current filter selection.
- **Robust data pipeline**: Handles Excel serial dates, missing values, inconsistent column names, and type coercion so filters never break.
- **REST endpoints**: JSON API for programmatic access and a health-check route.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| Data processing | Pandas, NumPy, OpenPyXL |
| Frontend | HTML templates (Jinja2), CSS, JavaScript |
| Data source | Excel (`.xlsx`) |

## 📂 Project Structure

```
SpendIQ-Credit-Card-Analytics/
├── app.py                # Flask app: data loading, filtering, aggregation, routes
├── requirements.txt      # Python dependencies
├── data/                 # Excel dataset (Transactions sheet)
├── templates/            # Jinja2 HTML templates (dashboard UI)
└── static/               # CSS / JS assets
```

## 📊 Dataset

The app reads the **`Transactions`** sheet from `data/credit_card_spending_analysis_dataset.xlsx` (if that file is missing, it falls back to the first `.xlsx` in `data/`).

Key fields used: `Transaction_ID`, `Customer_ID`, `Transaction_Date`, `Card_Type`, `Merchant`, `Category`, `City`, `Payment_Channel`, `Amount_INR`, `Cashback_INR`, `Reward_Points`, `Credit_Limit_INR`, `Utilization_Pct`, `International_Txn`, `Payment_Status`, `Risk_Flag`, `Age_Group`, `Gender`, `Weekday`.

## 🚀 How to Run & Open the Project

### Prerequisites
- **Python 3.9 or higher** ([download](https://www.python.org/downloads/)). Check with `python --version`
- **Git** ([download](https://git-scm.com/downloads)), or download the repo as a ZIP from GitHub
- A web browser (Chrome, Edge, Firefox)

### Step 1: Get the code

git clone https://github.com/pritammanik597-cpu/SpendIQ-Credit-Card-Analytics.git
cd SpendIQ-Credit-Card-Analytics
```
No Git? Click Code → Download ZIP on GitHub, extract it, and open the folder in a terminal.
```
### Step 2: Create a virtual environment (recommended)
```bash
python -m venv venv
```
Activate it:
```bash
venv\Scripts\activate           # Windows
source venv/bin/activate        # macOS / Linux
```

### Step 3: Install dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Check the dataset
Make sure the Excel file is inside the `data/` folder:
```
data/credit_card_spending_analysis_dataset.xlsx
```
It must contain a sheet named **`Transactions`**.

### Step 5: Start the app
```bash
python app.py
```
You should see:
```
Starting Credit Card Spending Dashboard...
Open this URL in your browser: http://127.0.0.1:5000
```

### Step 6: Open the dashboard
Open your browser and go to **http://127.0.0.1:5000**

To confirm the data loaded correctly, visit **http://127.0.0.1:5000/health**. It should return `{"status": "ok", ...}` with the row count.

To stop the app, press `Ctrl + C` in the terminal.

### Using the dashboard
1. Review the **KPI cards** at the top for a quick spend summary.
2. Use the **filters** (Category, City, Card Type, Payment Channel, Risk Flag, Gender, Payment Status) to narrow the data.
3. Type in the **search box** to find a transaction, merchant, or customer.
4. Scroll down to explore the **charts**, the **category insights table**, and the **recent transactions** list.
5. Set a filter back to **All** to reset it.

### Troubleshooting
| Problem | Fix |
|---|---|
| `python` not recognized | Reinstall Python and tick **Add Python to PATH**, or try `py` / `python3` |
| `ModuleNotFoundError` | Activate the virtual environment and run `pip install -r requirements.txt` again |
| `No Excel dataset found` | Place the `.xlsx` file inside the `data/` folder |
| Port 5000 already in use | Stop the other app, or change `port=5000` at the bottom of `app.py` |
| Blank charts | Check that the `Transactions` sheet has the expected column names |

## 🔌 API Endpoints

| Endpoint | Description |
|---|---|
| `GET /` | Main dashboard UI (supports filter query params) |
| `GET /api/summary` | JSON with KPIs, chart data, category stats, and recent transactions |
| `GET /health` | Health check: dataset name and row count |

**Supported filter parameters:** `category`, `city`, `card_type`, `payment_channel`, `risk_flag`, `gender`, `payment_status`, `search`

Example:
```
/api/summary?city=Mumbai&risk_flag=High
```

## 🔍 Skills Demonstrated

- Data cleaning and transformation with Pandas (type coercion, date parsing, null handling)
- Aggregation and KPI design for financial/transaction analytics
- Building a filterable, data-driven web dashboard with Flask
- Designing JSON APIs alongside server-rendered views
- Performance-minded loading using cached data (`lru_cache`)
- Presenting data in locale-appropriate formats (₹ Lakh / Crore)

## 🗺️ Future Enhancements

- Anomaly / fraud detection on high-risk transactions
- Customer segmentation (e.g. by spend and utilisation)
- Export filtered data to CSV / Excel
- Date-range picker and year-over-year comparison
- Cloud deployment (Render / Railway / Azure)

## 👤 Author

**Pritam Manik**
GitHub: [@pritammanik597-cpu](https://github.com/pritammanik597-cpu)

---

⭐ If you found this project useful, consider giving it a star
