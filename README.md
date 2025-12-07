# Kenya Real Estate Market Intelligence - PostgreSQL Analysis

This project analyzes Kenya real estate listings data to extract stable, trustworthy market signals at the neighborhood level.

## 🚀 Quick Start

### Prerequisites

- Python 3.7+
- PostgreSQL database access
- Required Python packages (see below)

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd postgres_analysis
   ```

2. **Install required packages**
   ```bash
   pip install psycopg2-binary pandas sqlalchemy plotly nbformat python-dotenv
   ```

3. **Set up database credentials**

   You have two options:

   **Option 1: Environment Variables (Recommended)**
   
   Set the following environment variables:
   ```bash
   export DB_NAME=your_database_name
   export DB_USER=your_database_user
   export DB_PASSWORD=your_database_password
   export DB_HOST=your_database_host
   export DB_PORT=5432
   ```
   
   On Windows PowerShell:
   ```powershell
   $env:DB_NAME="your_database_name"
   $env:DB_USER="your_database_user"
   $env:DB_PASSWORD="your_database_password"
   $env:DB_HOST="your_database_host"
   $env:DB_PORT="5432"
   ```

   **Option 2: Config File**
   
   Copy the example config file and fill in your credentials:
   ```bash
   cp config.example.py config.py
   ```
   
   Then edit `config.py` with your actual database credentials.

   ⚠️ **Important**: The `config.py` file is gitignored and will NOT be committed to the repository.

4. **Run the Jupyter notebook**
   ```bash
   jupyter notebook postgres_analysis.ipynb
   ```

## 📁 Project Structure

```
postgres_analysis/
├── postgres_analysis.ipynb    # Main analysis notebook
├── config.example.py          # Template for database credentials
├── config.py                  # Your actual credentials (gitignored)
├── .gitignore                 # Git ignore rules
├── README.md                  # This file
└── [other analysis files]
```

## 🔒 Security Notes

- **Never commit database credentials** to the repository
- The `config.py` file is automatically excluded via `.gitignore`
- Environment variables are the most secure option for credentials
- Always use `.env.example` or `config.example.py` as templates (without real credentials)

## 📊 Analysis Overview

The notebook performs comprehensive analysis including:

- Data quality profiling
- Price cleaning and outlier removal
- Location-level price trends
- Time series analysis
- Signal stability testing
- Interactive visualizations

## 🤝 Contributing

When contributing to this project:

1. Never commit files containing real credentials
2. Use `config.example.py` as a template for configuration
3. Ensure `.gitignore` is up to date
4. Test that the notebook works with environment variables

## 📝 License

[Add your license here]

