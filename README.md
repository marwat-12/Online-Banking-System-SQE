<div align="center">

# 🏦 Online Banking System — Software Quality Engineering

**Systematic testing of an online banking application: manual test design techniques plus Selenium and Pytest automation.**

[![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Selenium](https://img.shields.io/badge/Selenium-WebDriver-43B02A?style=for-the-badge&logo=selenium&logoColor=white)](https://www.selenium.dev/)
[![Pytest](https://img.shields.io/badge/Pytest-Framework-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)](https://pytest.org/)
[![Course](https://img.shields.io/badge/Course-SEC321%20SQE-blue?style=for-the-badge)](#)

![Online Banking SQE preview](assets/preview.gif)

**▶ [Watch preview video](assets/preview.mp4)**

</div>

---

This Software Quality Engineering (SQE) project evaluates the quality of an online banking system through systematic testing. The target application is the **ParaBank** demo banking system (https://parabank.parasoft.com/parabank). The project combines black-box and white-box test design, testing models (V-Model and Agile), performance and security testing, and a Selenium WebDriver automation suite written in Python with Pytest.

## 📸 Screenshots

| ParaBank login under test | Accounts overview |
|---|---|
| ![ParaBank login](assets/screenshots/01-parabank-login.png) | ![Accounts overview](assets/screenshots/02-accounts-overview.png) |

| Transfer funds | Transfer complete |
|---|---|
| ![Transfer funds](assets/screenshots/03-transfer-funds.png) | ![Transfer complete](assets/screenshots/04-transfer-complete.png) |

| Pytest automation run | HTML test report |
|---|---|
| ![Pytest run](assets/screenshots/05-pytest-run.png) | ![HTML report](assets/screenshots/06-html-test-report.png) |

## ✨ What the Project Covers

- System analysis, functional and non-functional quality requirements, and quality attributes
- **Equivalence Partitioning** and **Boundary Value Analysis** (for example fund-transfer amounts at minimum, maximum and just outside the valid range)
- **State Transition Testing** (account states: Active, Dormant, Locked)
- **White Box Testing** with control-flow analysis, branch coverage and data-flow testing
- **V-Model** implementation and an **Agile testing** framework (2-week sprint cycle)
- Regression testing strategy, performance testing and security testing
- **Selenium WebDriver automation** with Pytest, HTML reporting and parallel execution

## 🧪 Automated Test Suite

The suite in `test_banking_system_FIXED.py` contains five test classes:

| Test Class | Testing Area | Example Cases |
|---|---|---|
| `TestLogin` | Authentication | Valid login, invalid password, empty fields, SQL injection rejected, account lockout after 5 attempts |
| `TestFundTransfer` | Fund transfers | Minimum/maximum valid amounts, below-minimum and above-maximum rejection, negative amount, insufficient balance |
| `TestAccountFeatures` | Account features | Balance display, transaction history loading and reverse-chronological order |
| `TestAdminReports` | Admin panel | Admin access, database initialization, non-admin redirect |
| `TestSecurityBasic` | Security | XSS rejected in search, session expiry after logout, HTTPS enforced |

## 🛠️ Tech Stack

- **Language:** Python 3
- **Automation:** Selenium WebDriver 4.x with WebDriver Manager
- **Test framework:** Pytest, with Pytest-HTML reports and Pytest-xdist parallel runs
- **Browser:** Google Chrome
- **Application under test:** ParaBank demo (https://parabank.parasoft.com/parabank)

## 🗂️ Project Structure

```
Online-Banking-System-SQE/
├── test_banking_system_FIXED.py   # Selenium + Pytest automation suite
├── SQE PROJECT (1).pdf            # Full project report (50 pages)
└── assets/                        # Preview GIF/video and screenshots
    ├── preview.gif
    ├── preview.mp4
    └── screenshots/
```

## 🚀 How to Run the Tests

```bash
git clone https://github.com/marwat-12/Online-Banking-System-SQE.git
cd Online-Banking-System-SQE
pip install selenium pytest webdriver-manager pytest-html pytest-xdist

# Run the full suite with an HTML report
python -m pytest test_banking_system_FIXED.py -v -s --html=report.html

# Run in parallel browser instances
python -m pytest test_banking_system_FIXED.py -v -s -n 10 --html=report.html
```

> Note: the tests drive the live ParaBank demo site, so an internet connection and Google Chrome are required.

## 📄 Documents Included

- `SQE PROJECT (1).pdf` — the complete 50-page project report: quality requirements, test design techniques with diagrams, V-Model and Agile frameworks, automation results and screenshots (the screenshots above are taken from it).

## 🎓 Project Information

- **Course:** Software Quality Engineering (SEC321)
- **University:** Iqra University, Islamabad
- **Year:** 2026

## 👤 Author

**Mudassir Ghazi** — [@marwat-12](https://github.com/marwat-12)
