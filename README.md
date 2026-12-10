# A Multi-Perspective Fraud Detection Method for Multi-Participant E-Commerce Transactions

A Django + MySQL web application that detects fraudulent e-commerce transactions using multi-perspective transaction attributes (Order & Fulfilment, Product & Item, Payment, Shipping & Logistics) and an ensemble of Machine Learning classifiers (`Naive Bayes`, `SVM`, `Logistic Regression`, `Decision Tree`, and `Extra Tree`), styled with a Dark Cyber-Neon SOC UI.

## Setup & Run

1. **Start MySQL** in XAMPP Control Panel and import `Database/a_multiperspective_fraud_detection.sql` (if not already imported).
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the server:**
   ```bash
   cd a_multiperspective_fraud_detection
   python manage.py runserver
   ```
4. Open `http://127.0.0.1:8000/` in your browser.
   - **Service Provider Login:** `/serviceproviderlogin/` (`Admin` / `Admin`)
   - **Remote User Login:** `/login/` or register at `/Register1/`
