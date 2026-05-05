# 🥗 AI-Based Personalized Diet Recommendation System for Indian Consumers

An advanced AI-powered web application that delivers customized Indian diet plans, exercise recommendations, and regional recipe generation — tailored to each user's health profile and lifestyle.

---

## 📌 Overview

This system uses a **dual AI architecture** combining rule-based Machine Learning with the **Google Gemini API** to provide culturally relevant, nutritionally balanced, and scientifically accurate diet and fitness plans. It supports users with health conditions like diabetes, PCOS, thyroid disorders, and hypertension.

---

## ✨ Features

- 🍽️ **Personalized Diet Plans** — Breakfast, lunch, dinner & snacks based on TDEE/BMR calculations
- 🏋️ **7-Day Exercise Schedules** — Customized workouts based on fitness level and health conditions
- 👩‍🍳 **Recipe Generation** — Step-by-step cooking instructions with ingredient quantities adjusted per serving
- 🤖 **Gemini API Integration** — Dynamic, natural language diet and exercise recommendations
- 📊 **Interactive Dashboard** — Visual display of diet plans, calorie distribution, and progress tracking
- 📄 **PDF Export** — Download complete personalized health plans as PDF reports
- 🔐 **User Authentication** — Secure login, profile management, and plan history
- 🇮🇳 **Indian Food Database** — 13,394+ Indian food items across North, South, East & West regional cuisines

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Python 3.9+, Flask 2.3.3 |
| **Frontend** | HTML5, CSS3, JavaScript ES6+ |
| **AI / API** | Google Gemini API (gemini-1.5-flash / gemini-2.5-flash) |
| **Data Processing** | Pandas 2.0.3 |
| **Database** | SQLite3 |
| **ML Approach** | Rule-based filtering + Multi-criteria recommendation |
| **PDF Generation** | ReportLab / FPDF |
| **Security** | SHA hashing, CORS (Flask-CORS 4.0.0) |
| **Dev Tools** | Visual Studio Code |

---

## ⚙️ How It Works

1. **User inputs** age, gender, height, weight, activity level, food preferences, and health conditions
2. **BMR & TDEE** are calculated using the Mifflin-St Jeor equation
3. **ML filtering engine** screens 13,394+ food items based on health conditions, cuisine, and calorie needs
4. **Gemini API** generates dynamic, personalized diet plans, exercise routines, and recipes
5. **Dashboard** displays the complete plan with visual charts and a PDF download option

---

## 🚀 Getting Started

### Prerequisites
- Python 3.9 or higher
- Google Gemini API key

### Installation

```bash
# Clone the repository
git clone https://github.com/srilakshmi10-web/diet-recommendation-system.git
cd diet-recommendation-system

# Install dependencies
pip install -r requirements.txt

# Add your Gemini API key
# Create a .env file and add:
GEMINI_API_KEY=your_api_key_here

# Run the app
python app.py
```

Then open your browser and go to `http://localhost:5000`

---

## 📁 Project Structure

```
diet-recommendation-system/
├── app.py                  # Main Flask application
├── templates/              # HTML frontend pages
│   ├── index.html          # Landing page
│   ├── login.html          # Login/Register page
│   ├── diet_form.html      # User input form
│   └── dashboard.html      # Results dashboard
├── static/                 # CSS, JS, assets
├── data/
│   └── indian_food.csv     # 13,394+ Indian food items dataset
├── users.db                # SQLite database
├── requirements.txt        # Python dependencies
└── README.md
```

---

## 👩‍💻 Team

Developed as a final year B.Tech project at **Geethanjali Institute of Science and Technology, Nellore (2022–2026)**

| Name | Roll No |
|------|---------|
| N. Sri Lakshmi | 222U1A3236 |
| S. Sri Bhanu | 222U1A3255 |
| Ch. Siva Gayathri | 222U1A3209 |
| K. Kalpana | 222U1A3226 |

**Guide:** Mr. M. Venkateswarlu, M.Tech — Assistant Professor, Dept. of CSE (Data Science)

---

## 📄 License

This project is for academic purposes. All rights reserved © 2026.
