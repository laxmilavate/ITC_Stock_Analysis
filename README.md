# 📊 ITC Stock Market Analysis using PySpark

A comprehensive stock market data analysis project analyzing **29 years of ITC Limited stock data** (1996-2024) using **Apache PySpark** and **SparkSQL** for big data processing and trend forecasting.

## 🎯 Project Overview

This project demonstrates advanced data engineering and analytics capabilities by processing 7,250+ trading days of historical stock data to derive actionable insights for investment strategies.

## 📁 Project Structure

```
ITC-Stock-Analysis/
│
├── Project__ITC_Stock_Analysis.ipynb    # Main Jupyter notebook with complete analysis
├── requirements.txt                      # Python dependencies
├── README.md                             # Project documentation
|── ITC.csv                               # Historical stock data
|── Documentation_ITC_Stock_Analysis.pdf                     


## 🚀 Features

### Phase 1: Data Loading & Understanding
- ✅ PySpark environment setup with Java 8
- ✅ CSV data ingestion and schema validation
- ✅ Data quality checks (NULL values, duplicates)
- ✅ Initial exploratory analysis

### Phase 2: Feature Engineering
- ✅ **Daily Returns** calculation (percentage change)
- ✅ **Moving Averages** (50-day and 200-day SMA)
- ✅ **Volatility Analysis** (30-day rolling standard deviation)
- ✅ **Technical Indicators** for trend analysis

### Phase 3: Exploratory Data Analysis (EDA)
- ✅ Comprehensive statistical summaries
- ✅ Price trend analysis over 29 years
- ✅ Volume analysis and high-activity days
- ✅ Monthly and seasonal pattern detection

### Phase 4: Correlation & Trend Analysis
- ✅ Volume-Price correlation (-0.29)
- ✅ Moving average crossover signals (Golden/Death Cross)
- ✅ Volatility trend identification
- ✅ Anomaly detection (outliers)

### Phase 5: Strategic Insights
- ✅ Investment recommendations (Long-term, Short-term, Risk-averse)
- ✅ Risk management strategies
- ✅ Seasonal trading patterns
- ✅ Current market position analysis

## 📊 Key Insights

### Overall Performance
- **Price Range**: ₹4.18 to ₹522.75
- **Total Growth**: 12,399% over 29 years
- **Average Daily Return**: 0.08% (Low volatility)
- **Volatility (Std Dev)**: 2.02% (Moderate risk)

### Trend Analysis (as of Nov 2024)
- **Current Price**: ₹472.20
- **Market Trend**: Bullish (Golden Cross detected)
- **50-day MA**: ₹498.16
- **200-day MA**: ₹456.64

### Seasonal Patterns
- **Best Months**: July-September (Q3)
- **Weakest Months**: February-March (Q1)
- **Highest Volume**: November 1997 (1.29B shares)

## 🛠️ Technologies Used

- **Apache PySpark 3.5.1** - Big Data Processing
- **PySpark SQL** - SQL-based data analysis
- **Python 3.8+** - Core programming language
- **Jupyter Notebook** - Interactive development
- **Pandas** - Data manipulation (for visualization prep)
- **Matplotlib & Seaborn** - Data visualization
- **Java 8** - PySpark runtime environment

## 📋 Prerequisites

- Python 3.8 or higher
- Java 8 (OpenJDK)
- Minimum 4GB RAM
- Google Colab or Local Jupyter environment

## 🔧 Installation

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/ITC-Stock-Analysis.git
cd ITC-Stock-Analysis
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Install Java (if not already installed)
```bash
# For Ubuntu/Debian
sudo apt-get update
sudo apt-get install openjdk-8-jdk-headless

# For macOS
brew install openjdk@8

# For Windows
# Download and install from Oracle or AdoptOpenJDK
```

### 4. Set Java Environment Variable
```bash
# Linux/Mac
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64

# Windows
setx JAVA_HOME "C:\Program Files\Java\jdk1.8.0_xxx"
```

## 🎮 Usage

### Running in Google Colab (Recommended)
1. Upload the notebook to Google Colab
2. Upload your `ITC.csv` file to `/content/sample_data/`
3. Run all cells sequentially

### Running Locally
```bash
# Start Jupyter Notebook
jupyter notebook

# Open Project__ITC_Stock_Analysis.ipynb
# Run all cells
```

### Quick Start Example
```python
from pyspark.sql import SparkSession

# Initialize Spark
spark = SparkSession.builder \
    .appName("ITCStockAnalysis") \
    .config("spark.driver.memory", "4g") \
    .getOrCreate()

# Load data
df = spark.read.csv("data/ITC.csv", header=False)

# Start analysis
df.show(5)
```

## 📈 Sample Outputs

### Summary Statistics
```
Min Price: ₹4.18
Max Price: ₹522.75
Avg Price: ₹138.38
Total Trading Days: 7,250
```

### Current Market Signal
```
Trend: Bullish (Golden Cross)
Signal: Moderate Sell
Recommendation: Monitor 50-day MA for reversal
```


## 🎯 Investment Strategies

### Long-Term Investors
- Entry: Buy on Golden Cross (MA_50 > MA_200)
- Exit: Sell on Death Cross (MA_50 < MA_200)
- Stop Loss: Below 200-day MA

### Short-Term Traders
- Entry: Buy on 50-day MA support
- Exit: Sell on 50-day MA resistance
- Confirm with 20%+ volume increase

### Risk-Averse
- Strategy: Dollar-cost averaging
- Timing: Only when Price > MA_50 > MA_200
- Diversification: Balance across sectors

## 🔬 Analysis Methodology

1. **Data Cleaning**: Remove nulls, duplicates, format dates
2. **Feature Engineering**: Calculate returns, moving averages, volatility
3. **Statistical Analysis**: Correlations, trends, distributions
4. **Signal Generation**: Crossovers, volume spikes, outliers
5. **Strategic Insights**: Recommendations based on patterns

## 📝 Key Findings

1. ✅ ITC is a **stable, low-volatility** stock with consistent growth
2. ✅ **Seasonal patterns** exist - Q3 outperforms other quarters
3. ✅ **Volume inversely correlates** with price (good risk indicator)
4. ✅ **Moving average crossovers** reliably signal trend changes
5. ✅ **Current bullish trend** but showing short-term consolidation

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.


## 🙏 Acknowledgments

- ITC Limited for historical stock data
- Apache Spark community for excellent documentation
- PySpark developers for powerful big data tools
- Google Colab for free computing resources

## 📚 References

- [Apache PySpark Documentation](https://spark.apache.org/docs/latest/api/python/)
- [Technical Analysis Basics](https://www.investopedia.com/technical-analysis-4689657)
- [Moving Average Strategies](https://www.investopedia.com/terms/m/movingaverage.asp)

## ⚠️ Disclaimer

This analysis is for **educational purposes only**. It does not constitute financial advice. Always consult with a qualified financial advisor before making investment decisions. Past performance does not guarantee future results.

