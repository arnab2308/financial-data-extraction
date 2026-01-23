# 🚀 AI-Powered Financial Data Extraction Tool

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/arnab2308/financial-data-extraction/blob/main/financial_data_extraction.ipynb)

**Automated extraction of structured financial data from unstructured PDF reports using Large Language Models (LLMs).**

![Demo](assets/demo_visualization.png)

---

## 📋 Overview

This tool automates the extraction of financial metrics from PDF reports, reducing manual data entry by **90%+**. Originally designed for private capital fund reporting, it works with any financial statement format.

### Key Features

- 📄 **Multi-format Support**: Corporate Annual Reports, Private Equity/Credit funds, Quarterly statements
- 🤖 **Multi-LLM Provider**: Supports Groq (free), Google Gemini (free), OpenAI, Anthropic Claude
- 🇮🇳 **Indian GAAP/Ind AS Compatible**: Handles Crore/Lakh units, Indian terminology
- 📊 **Auto-calculated Metrics**: EBITDA, D/E ratio, ROE, Interest Coverage, YoY Growth
- ✅ **Data Validation**: Balance sheet equation checks, completeness scoring
- 📈 **Visualizations**: Auto-generated charts for quick analysis
- 💾 **Export**: JSON and CSV output for downstream analysis

### Use Cases

| Industry | Application |
|----------|-------------|
| **Private Equity** | Portfolio company monitoring, fund reporting |
| **Private Credit** | Loan covenant tracking, borrower analysis |
| **Asset Management** | NAV reconciliation, exposure analysis |
| **Investment Banking** | Due diligence, deal screening |
| **Research** | Company analysis, sector studies |

---

## 🏗️ Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   PDF Report    │────▶│   LLM Provider  │────▶│  Structured     │
│   (Unstructured)│     │  (Groq/Gemini/  │     │  JSON Output    │
│                 │     │   GPT/Claude)   │     │                 │
└─────────────────┘     └─────────────────┘     └────────┬────────┘
                                                         │
                        ┌────────────────────────────────┼────────────────────────────────┐
                        ▼                                ▼                                ▼
                ┌───────────────┐              ┌─────────────────┐              ┌─────────────────┐
                │  Calculated   │              │   Validation    │              │  Visualization  │
                │   Metrics     │              │    Engine       │              │    & Export     │
                │ (EBITDA, ROE) │              │ (BS equation)   │              │  (Charts, CSV)  │
                └───────────────┘              └─────────────────┘              └─────────────────┘
```

---

## 🚀 Quick Start

### Option 1: Google Colab (Recommended - No Setup Required)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/arnab2308/financial-data-extraction/blob/main/financial_data_extraction.ipynb)

1. Click the badge above
2. Get a free API key from [Groq](https://console.groq.com/keys) (30 seconds, no credit card)
3. Upload your PDF and run!

### Option 2: Local Installation

```bash
# Clone repository
git clone https://github.com/arnab2308/financial-data-extraction.git
cd financial-data-extraction

# Install dependencies
pip install -r requirements.txt

# Run Jupyter notebook
jupyter notebook financial_data_extraction.ipynb
```

---

## 📊 Sample Output

### Extracted from Reliance Industries Annual Report 2024-25

| Metric | Value | Unit |
|--------|-------|------|
| Total Assets | 19,50,121 | ₹ Crore |
| Total Equity | 10,09,626 | ₹ Crore |
| Revenue | 9,80,136 | ₹ Crore |
| Profit After Tax | 80,787 | ₹ Crore |
| **EBITDA** (calculated) | 1,83,422 | ₹ Crore |
| **Debt/Equity** (calculated) | 0.41x | - |
| **Net Profit Margin** (calculated) | 8.24% | - |
| **ROE** (calculated) | 9.58% | - |

### Auto-Generated Visualizations

![Financial Charts](assets/financial_charts.png)

---

## 🔧 Supported LLM Providers

| Provider | Free Tier | PDF Support | Speed | Best For |
|----------|-----------|-------------|-------|----------|
| **Groq** | ✅ Generous | Text extraction | ⚡ Fastest | Production use |
| **Google Gemini** | ✅ Limited | Native PDF | Fast | Small PDFs |
| **OpenAI GPT-4** | ❌ Paid | Text extraction | Medium | Highest accuracy |
| **Anthropic Claude** | ❌ Paid | Native PDF | Medium | Complex documents |

---

## 📁 Project Structure

```
financial-data-extraction/
├── financial_data_extraction.ipynb  # Main notebook (Colab-ready)
├── requirements.txt                  # Python dependencies
├── README.md                         # This file
├── LICENSE                           # MIT License
├── assets/                           # Images for README
│   ├── demo_visualization.png
│   └── financial_charts.png
├── examples/                         # Sample outputs
│   ├── RIL_financials.json
│   └── RIL_financials.csv
└── docs/                             # Additional documentation
    └── METHODOLOGY.md
```

---

## 🎯 Metrics Extracted

### Balance Sheet
- Total Assets, Current/Non-Current Assets
- Property, Plant & Equipment, Intangibles, Goodwill
- Cash & Equivalents, Inventories, Trade Receivables
- Total Equity, Share Capital, Reserves
- Total Liabilities, Borrowings (Current/Non-Current)
- Trade Payables, Deferred Tax Liabilities

### Income Statement
- Revenue, Other Income, Total Income
- Cost of Materials, Employee Costs
- Depreciation, Finance Costs, Other Expenses
- Profit Before Tax, Tax Expense, Profit After Tax
- EPS (Basic & Diluted)

### Cash Flow
- Operating, Investing, Financing Activities
- Net Change in Cash, Opening/Closing Cash

### Auto-Calculated Metrics
- **EBITDA** = PBT + Finance Costs + Depreciation
- **Net Debt** = Total Borrowings - Cash
- **Current Ratio** = Current Assets / Current Liabilities
- **Debt/Equity** = Total Debt / Shareholders' Equity
- **Debt/EBITDA** = Total Debt / EBITDA
- **Interest Coverage** = EBIT / Finance Costs
- **Net Profit Margin** = PAT / Revenue
- **ROE** = PAT / Shareholders' Equity
- **ROA** = PAT / Total Assets
- **YoY Growth** (Revenue, Profit)

---

## 🔒 Data Validation

The tool performs automatic validation checks:

1. **Balance Sheet Equation**: Assets = Equity + Liabilities (1% tolerance)
2. **Cash Flow Reconciliation**: Opening + Net Change = Closing
3. **Completeness Score**: % of key fields successfully extracted
4. **Ratio Consistency**: Cross-validates calculated ratios

---

## 🛠️ Technical Details

### JSON Error Handling

LLMs sometimes return invalid JSON. The tool automatically fixes:
- Arithmetic expressions (`12758 + 12472` → `25230`)
- Trailing commas
- Truncated responses (closes unclosed braces)
- Python `None`/`NaN` → JSON `null`

### Prompt Engineering

The extraction prompt is optimized for:
- Indian financial statement terminology (Ind AS)
- Multiple currency units (Crore, Lakhs, Millions)
- Both current and previous year data extraction

---

## 📈 Future Roadmap

- [ ] Batch processing for multiple PDFs
- [ ] Support for scanned PDFs (OCR integration)
- [ ] Database storage (PostgreSQL/MongoDB)
- [ ] REST API endpoint
- [ ] Comparison across multiple periods
- [ ] Sector-specific extraction templates

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Arnab Banerjee**

- GitHub: [@arnab2308](https://github.com/arnab2308)
- LinkedIn: [arnabbanerjee2308](https://linkedin.com/in/arnabbanerjee2308)

---

## 🙏 Acknowledgments

- [Groq](https://groq.com/) for providing free LLM inference
- [Google AI Studio](https://aistudio.google.com/) for Gemini API access
- [Anthropic](https://www.anthropic.com/) and [OpenAI](https://openai.com/) for their APIs

---