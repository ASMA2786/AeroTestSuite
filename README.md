# AeroTestSuite ✈️

## Description  
**AeroTestSuite** is a Python-based automated testing framework for validating critical functionalities such as **login**, **dashboard**, and **API endpoints**.  
Built with **pytest**, it ensures accuracy, reliability, and maintainability of features through modular test cases.  

---

## Features  
- 🔐 **Login Tests** – Validate authentication flow.  
- 📊 **Dashboard Tests** – Verify UI components and data rendering.  
- 🌐 **API Tests** – Ensure API endpoints respond correctly.  
- ⚡ Lightweight, easy to run, and extendable.  

---

## Installation  

1. Clone the repository:  
   ```bash
   git clone https://github.com/ASMA2786/AeroTestSuite.git
   cd AeroTestSuite
2. Create and activate a virtual environment:
  python -m venv venv
  venv\Scripts\activate    # On Windows
  source venv/bin/activate # On Linux/Mac
3. Install dependencies:
   pip install -r requirements.txt

### Running Tests
Run all test cases with:
pytest
Run tests with detailed output:
pytest -v
Run a specific test file (example: login):
pytest tests/test_login.py
### Project Structure:
AeroTestSuite/
│── tests/
│   ├── test_login.py       # Login functionality tests
│   ├── test_dashboard.py   # Dashboard validation tests
│   ├── test_api.py         # API endpoint tests
│── requirements.txt        # Project dependencies
│── README.md               # Project documentation
### Future Enhancements:
✅ Integration with Selenium for UI automation.
✅ CI/CD pipeline setup with GitHub Actions.
✅ Test coverage reports with pytest-cov.
### Author:
👩‍💻 Developed by Asma Shaik


