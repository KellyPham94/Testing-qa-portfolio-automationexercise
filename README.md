# E-Commerce Testing Portfolio (AutomationExercise)

Hi! I'm Kelly Pham, an aspiring QA Tester. This repository is my personal practice project where I apply **ISTQB** fundamentals to test **[AutomationExercise](https://automationexercise.com)**.

I started with structured manual testing (test analysis, test design, and test execution) and am now working on learning UI automation, API testing, and SQL step by step.

## 🛠️ Environment & Tools
- **Application:** [AutomationExercise](https://automationexercise.com)
- **Browser / OS:** Google Chrome, Windows
- **Current Focus:** Manual Testing (ISTQB techniques)
- **Next to Learn:** Python, Selenium, Pytest (POM), Postman, SQL

## ✅ Manual Testing Progress

I have written and executed manual test cases for three core modules, keeping track of results and screenshots in the execution report.

| Module | Test Cases | Executed Date | Total | Pass | Fail |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Auth (Signup / Login / Logout) | [`TC_AUTH.md`](docs/test_cases/TC_AUTH.md) | 2026-12-06 | 9 | 9 | 0 |
| Cart (Add / Remove / Persistence) | [`TC_CART.md`](docs/test_cases/TC_CART.md) | 2026-12-14 | 5 | 5 | 0 |
| Checkout & Payment (E2E / Invoice) | [`TC_CHECKOUT.md`](docs/test_cases/TC_CHECKOUT.md) | 2026-12-15 | 7 | 7 | 0 |
| **Total** | | | **21** | **21** | **0** |

Full details and evidence screenshots: **[Test_Execution_Report.md](docs/Test_Execution_Report.md)**

## 📝 Techniques Practiced
- **Equivalence Partitioning:** Testing valid vs. invalid login data, logged-in vs. guest checkout.
- **Boundary Value Analysis:** Removing the last item in the cart, checking empty-cart behavior.
- **Data-Driven Design:** Putting payment card validation cases into a simple table so they can easily be turned into parameterized tests later.
- **End-to-End & Exploratory Testing:** Walking through the full purchase flow (including downloading `invoice.txt`) and taking notes in [`Exploratory_Notes.md`](docs/Exploratory_Notes.md).

## 📂 Project Structure
```text
ECommerceTestingPortfolio/
├── docs/
│   ├── test_cases/             # Manual test cases (Auth, Cart, Checkout)
│   ├── screenshots/            # Test execution evidence
│   ├── Exploratory_Notes.md    # Notes from exploring the app
│   ├── Test_Analysis.md        # Basic test scope and analysis
│   └── Test_Execution_Report.md
├── pages/                      # Page Object classes (in progress)
├── tests/                      # Automated tests with Pytest (in progress)
├── conftest.py
├── main.py
└── README.md  
```

## 📌 Roadmap (Next Steps)
- [x] Complete manual test design and execution for Auth, Cart, and Checkout.
- [ ] Set up basic UI automation with Python, Selenium, Pytest, and POM.
- [ ] Practice API testing on public endpoints using Postman.
- [ ] Add a small SQL practice section for data verification.



