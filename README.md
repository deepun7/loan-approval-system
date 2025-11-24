# 🏦 Loan Approval Prediction System

This project is a **Machine Learning + Streamlit** web application that predicts whether a loan application will be approved based on applicant details.  
It uses a trained ML model (`Model1.pkl`) to make real-time predictions in an easy-to-use web interface.

---

## 📌 Project Overview

Loan approval is a critical process in the banking and financial industry.  
This project automates the decision-making process by evaluating user inputs such as income, credit score, employment status, and loan amount to predict **loan approval status**.

The goal is to create a simple and interactive interface where users can:
- Enter their personal and financial details
- Get instant predictions on loan approval
- Understand how different factors affect eligibility

---

## 🧰 Tech Stack

- **Python**
- **Streamlit** — for interactive UI
- **Scikit-learn / ML model** — for prediction
- **PIL** — for handling images (logo or icons)
- Pickle — to load the pre-trained model

---

## 📁 Project Structure

```
├── app.py                # Streamlit web application
├── Model1.pkl            # Trained ML model file
├── README.md             # Documentation
└── requirements.txt      # Python dependencies (optional)
```

---

## ⚙️ How to Run the Project

1. **Clone the Repository**
   ```bash
   git clone https://github.com/Krunal2901/Loan-Approval-system-.git
   cd Loan-Approval-system-
   ```

2. **Create and Activate Virtual Environment (optional but recommended)**
   ```bash
   python -m venv venv
   venv\Scripts\activate        # For Windows
   source venv/bin/activate     # For Mac/Linux
   ```

3. **Install Dependencies**
   ```bash
   pip install streamlit pillow scikit-learn
   ```

4. **Run the App**
   ```bash
   streamlit run app.py
   ```

5. Open the provided local URL in your browser to use the application.

---

## 🧠 Features

- Interactive **Streamlit UI**
- Real-time prediction using a pre-trained ML model
- Supports multiple input factors:
  - Gender  
  - Marital Status  
  - Dependents  
  - Education  
  - Employment Status  
  - Monthly Income  
  - Loan Amount & Duration  
  - Credit Score  
  - Property Area
- Displays user-friendly messages for approved or rejected applications

---

## 📝 Example Use Case

| Input Factor              | Example Value            |
|----------------------------|--------------------------|
| Gender                     | Male                     |
| Marital Status             | Yes                      |
| Education                  | Graduate                 |
| Monthly Income             | 5000                     |
| Loan Amount                | 150000                   |
| Loan Duration              | 1 Year                   |
| Credit Score               | Above 500                |

✅ **Output:**  
🎉 Congratulations, your loan has been approved.

---

## 🚀 Future Enhancements

- Add database to store loan applications
- Use more advanced ML models or deep learning
- Deploy the app on the cloud (e.g., Streamlit Cloud / AWS / Render)
- Add explanation for predictions (e.g., SHAP or LIME)
- Add admin dashboard for analytics

---

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🏷️ Tags

#MachineLearning #Streamlit #LoanPrediction #Fintech #Python #AI #DataScience #WebApp

---

## 👤 Author

**Krunal Patoliya**  
[GitHub](https://github.com/Krunal2901)
