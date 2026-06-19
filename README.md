# Walmart Sales Analysis

A comprehensive data analytics project that explores Walmart sales data using MySQL for data extraction and business insights and Plotly for interactive visualizations. The project focuses on uncovering sales trends, customer behavior, product performance, revenue patterns, and branch-wise business metrics through SQL-driven analysis and dynamic dashboards.

## 📊 Project Overview

This project loads Walmart sales data from CSV, cleans it, stores it in MySQL, and provides interactive visualizations and analytics.

**Key Features:**
- ✅ CSV data loading and cleaning
- ✅ Data validation and duplicate removal
- ✅ Currency conversion ($ to float)
- ✅ MySQL database integration
- ✅ Interactive Plotly visualizations
- ✅ Comprehensive sales analytics

## 📁 Project Structure

```
project_sales/
├── my_env1/                      # Python virtual environment
│   └── project.ipynb             # Main Jupyter notebook
├── Walmart.csv                   # Raw sales data
├── README.md                     # This file
├── .gitignore                    # Git ignore file
└── requirements.txt              # Python dependencies
```

## 🔧 Installation

### Prerequisites
- Python 3.8+
- MySQL 8.0+
- Git

### Setup Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/walmart-sales-analysis.git
   cd walmart-sales-analysis
   ```

2. **Create virtual environment:**
   ```bash
   python -m venv my_env1
   my_env1\Scripts\activate  # Windows
   source my_env1/bin/activate  # Linux/Mac
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Setup MySQL Database:**
   ```sql
   CREATE DATABASE IF NOT EXISTS sales CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE USER 'sales_user'@'localhost' IDENTIFIED BY 'StrongPass123';
   GRANT ALL PRIVILEGES ON sales.* TO 'sales_user'@'localhost';
   FLUSH PRIVILEGES;
   ```

5. **Run the notebook:**
   - Open Jupyter Notebook
   - Load `project.ipynb`
   - Run cells sequentially

## 📊 Available Visualizations

1. **Revenue by Branch** - Bar chart comparison
2. **Revenue by Category** - Pie chart distribution
3. **Top 10 Cities by Revenue** - Horizontal bar chart
4. **Payment Method Analysis** - Transaction & revenue breakdown
5. **Average Rating by Category** - Quality metrics
6. **Profit by Category** - Profitability comparison
7. **Branch Performance** - Revenue vs Transactions
8. **Price vs Rating** - Correlation analysis
9. **KPI Summary** - Key performance indicators

## 📈 Key Metrics

The analysis provides:
- Total Revenue
- Total Transactions
- Average Order Value
- Average Customer Rating
- Branch Performance
- Product Category Analysis
- Customer Payment Preferences
- Profit Margins

## 🗄️ Database

**Database Name:** `sales`

**Table:** `Walmart`

**Columns:**
- invoice_id (bigint)
- Branch (text)
- City (text)
- category (text)
- unit_price (double)
- quantity (double)
- date (text)
- time (text)
- payment_method (text)
- rating (double)
- profit_margin (double)
- TotalPrice (double)

## 🔐 Security Notes

⚠️ **Important:**
- Never commit passwords or sensitive data
- Update `.gitignore` with your local configs
- Use environment variables for credentials
- Database credentials stored separately

## 📝 Usage

```python
# Load data
df = pd.read_csv("../Walmart.csv", encoding_errors="ignore")

# Connect to MySQL
engine = create_engine('mysql+pymysql://sales_user:password@localhost:3306/sales')

# Query and visualize
import plotly.express as px
data = pd.read_sql("SELECT * FROM Walmart", engine)
fig = px.bar(data, x='Branch', y='TotalPrice')
fig.show()
```

## 🛠️ Technologies Used

- **Python 3.x** - Data processing
- **Pandas** - Data manipulation
- **SQLAlchemy** - ORM & database
- **PyMySQL** - MySQL connector
- **Plotly** - Interactive visualizations
- **Jupyter** - Notebook environment
- **MySQL 8.0** - Database

## 📄 Files

- `project.ipynb` - Main analysis notebook
- `Walmart.csv` - Raw data file
- `requirements.txt` - Python packages
- `.gitignore` - Git configuration

## 🚀 Future Enhancements

- [ ] Add more advanced analytics
- [ ] Create REST API for data access
- [ ] Build web dashboard (Flask/Django)
- [ ] Add machine learning predictions
- [ ] Time-series forecasting
- [ ] Real-time data pipeline

## 📧 Contact

For questions or suggestions, feel free to reach out!

## 📜 License

This project is open source and available under the MIT License.

---

**Last Updated:** June 2026
**Version:** 1.0
