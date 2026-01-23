# 📚 Methodology: AI-Powered Financial Data Extraction

## Overview

This document explains the technical approach and methodology behind the automated financial data extraction tool.

---

## 1. Problem Statement

Financial analysts spend significant time manually extracting data from PDF financial reports into spreadsheets. This process is:
- **Time-consuming**: 30-60 minutes per report
- **Error-prone**: Manual transcription errors
- **Inconsistent**: Different analysts may interpret data differently
- **Not scalable**: Cannot process hundreds of reports efficiently

---

## 2. Solution Architecture

### 2.1 High-Level Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   PDF       │     │   Text      │     │   LLM       │     │  Structured │
│   Input     │────▶│  Extraction │────▶│  Processing │────▶│   JSON      │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
                                                                   │
                    ┌──────────────────────────────────────────────┘
                    ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Metric    │     │   Data      │     │   Export    │
│ Calculation │────▶│ Validation  │────▶│  (CSV/JSON) │
└─────────────┘     └─────────────┘     └─────────────┘
```

### 2.2 Component Details

#### A. PDF Text Extraction
- **Library**: PyPDF2
- **Method**: Extract text from each page sequentially
- **Handling**: Concatenate all pages with newline separators
- **Limitation**: Does not handle scanned PDFs (OCR not implemented)

#### B. LLM Processing
- **Providers**: Groq, Google Gemini, OpenAI GPT-4, Anthropic Claude
- **Approach**: Zero-shot prompting with structured output request
- **Output Format**: JSON with predefined schema

#### C. JSON Parsing & Error Handling
- **Challenge**: LLMs sometimes return invalid JSON
- **Solutions implemented**:
  - Evaluate arithmetic expressions (e.g., `12758 + 12472` → `25230`)
  - Remove trailing commas
  - Close unclosed braces/brackets
  - Convert Python `None` to JSON `null`

#### D. Metric Calculation
- **Derived metrics**: Calculated from extracted base data
- **Formulas**: See Section 4 below

#### E. Validation
- **Balance Sheet Check**: Assets = Equity + Liabilities (±1% tolerance)
- **Completeness Score**: Percentage of key fields extracted

---

## 3. Prompt Engineering

### 3.1 Design Principles

1. **Explicit Output Format**: Provide exact JSON structure expected
2. **Domain Terminology**: Use terms matching the source document
3. **Clear Instructions**: Specify number formatting, null handling
4. **Negative Examples**: Tell LLM what NOT to do (e.g., no arithmetic)

### 3.2 Key Prompt Elements

```
CRITICAL RULES:
1. Return ONLY valid JSON - no markdown, no comments
2. Use NUMBERS only (not expressions like "12758 + 12472")
3. Use null for missing data
4. Remove commas from numbers (1950121, not 19,50,121)
```

### 3.3 Indian Financial Statement Handling

Indian financial statements (Ind AS) use specific terminology:

| Indian Term | Mapped To |
|-------------|-----------|
| Revenue from Operations | revenue |
| Finance Costs | finance_costs |
| Profit Before Tax | profit_before_tax |
| Profit for the year | profit_after_tax |

### 3.4 Currency Unit Detection

The prompt asks LLM to identify:
- Currency (INR, USD, EUR)
- Unit (Crore, Lakh, Million, Thousand)

---

## 4. Calculated Metrics

### 4.1 Profitability Metrics

| Metric | Formula |
|--------|---------|
| **EBITDA** | Profit Before Tax + Finance Costs + Depreciation |
| **EBIT** | EBITDA - Depreciation |
| **Net Profit Margin** | (Profit After Tax / Revenue) × 100 |
| **ROE** | (Profit After Tax / Shareholders' Equity) × 100 |
| **ROA** | (Profit After Tax / Total Assets) × 100 |

### 4.2 Leverage Metrics

| Metric | Formula |
|--------|---------|
| **Total Debt** | Borrowings (Non-Current) + Borrowings (Current) |
| **Net Debt** | Total Debt - Cash & Equivalents |
| **Debt/Equity** | Total Debt / Shareholders' Equity |
| **Debt/EBITDA** | Total Debt / EBITDA |
| **Interest Coverage** | EBIT / Finance Costs |

### 4.3 Liquidity Metrics

| Metric | Formula |
|--------|---------|
| **Current Ratio** | Current Assets / Current Liabilities |

### 4.4 Growth Metrics

| Metric | Formula |
|--------|---------|
| **Revenue Growth** | ((Current Revenue - Previous Revenue) / Previous Revenue) × 100 |
| **Profit Growth** | ((Current PAT - Previous PAT) / Previous PAT) × 100 |

---

## 5. Data Validation

### 5.1 Balance Sheet Equation

```python
# Check: Assets = Equity + Liabilities
expected = total_equity + total_liabilities
difference = abs(total_assets - expected)
tolerance = total_assets * 0.01  # 1% tolerance

is_balanced = difference <= tolerance
```

**Why 1% tolerance?**
- Rounding differences in source documents
- Minor extraction errors that don't materially affect analysis

### 5.2 Completeness Scoring

```python
key_fields = [
    'total_assets', 'total_equity', 'total_liabilities',
    'revenue', 'profit_before_tax', 'profit_after_tax',
    'operating_activities'
]

completeness = (fields_extracted / total_fields) * 100
```

---

## 6. Error Handling

### 6.1 JSON Parsing Errors

| Error Type | Solution |
|------------|----------|
| Arithmetic expressions | Regex + eval() for safe expressions |
| Trailing commas | Regex removal before `}` or `]` |
| Truncated response | Count braces, append missing closures |
| Python None/NaN | String replacement to JSON null |

### 6.2 LLM Rate Limits

- **Detection**: HTTP 429 status or "rate_limit" in error
- **Handling**: Exponential backoff (2s, 4s, 8s delays)
- **Fallback**: Try alternative models in sequence

### 6.3 Provider Failover

```python
models = ["llama-3.3-70b-versatile", "llama-3.1-70b-versatile", "mixtral-8x7b-32768"]

for model in models:
    try:
        return call_api(model)
    except ModelNotFoundError:
        continue  # Try next model
```

---

## 7. Limitations

1. **Scanned PDFs**: Text extraction fails; OCR integration needed
2. **Complex Tables**: May misalign multi-column data
3. **Non-English**: Optimized for English; other languages untested
4. **Consolidated vs Standalone**: May confuse if both present
5. **Historical Data**: Currently extracts 2 years; more requires prompt changes

---

## 8. Future Improvements

1. **OCR Integration**: Tesseract or cloud OCR for scanned documents
2. **Table Detection**: Use vision models to identify table structures
3. **Multi-period Extraction**: Extract 5+ years of historical data
4. **Confidence Scores**: LLM self-assessment of extraction accuracy
5. **Human-in-the-loop**: Flag low-confidence extractions for review

---

## 9. References

- [PyPDF2 Documentation](https://pypdf2.readthedocs.io/)
- [Groq API Documentation](https://console.groq.com/docs)
- [Google Gemini API](https://ai.google.dev/docs)
- [Indian Accounting Standards (Ind AS)](https://www.mca.gov.in/MinistryV2/indian+accounting+standards.html)

---

## 10. Version History

| Version | Date | Changes |
|---------|------|---------|
| v1.0 | Jan 2025 | Initial release with single provider |
| v2.0 | Jan 2025 | Multi-provider support |
| v3.0 | Jan 2025 | Rate limit handling |
| v4.0 | Jan 2025 | Indian GAAP support, calculated metrics |
| v5.0 | Jan 2025 | Robust JSON parsing, error recovery |
