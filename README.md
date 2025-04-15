# 💼 Job Recommendation System (Flask + ML)

This is a **Job Recommendation Web App** built with Flask and powered by Machine Learning. The system suggests jobs to users based on their skills and profile data. It includes a full-featured user authentication system, job management, and email support—all backed by a MySQL database and scikit-learn for ML logic.

---

## 🚀 Features

- 🔐 **User Authentication**: Sign-up, login, password hashing with Bcrypt.
- 🧠 **Machine Learning**: Skill-based job recommendation using scikit-learn.
- 🗃️ **MySQL Integration**: Stores users, jobs, skills, and recommendations.
- 📧 **Email Support**: For password recovery and user notifications.
- 📊 **Data Handling**: Uses pandas and openpyxl to manage Excel datasets.
- 🌐 **Admin Panel**: Manage job listings and user info.
- 📦 **Production Ready**: Deployable with Gunicorn and environment variables.

---

## ⚙️ Tech Stack

- **Backend**: Flask
- **Database**: MySQL
- **ML Libraries**: scikit-learn, pandas, numpy
- **Email Services**: Flask-Mail
- **Security**: Flask-Bcrypt, email-validator
- **Deployment**: Gunicorn-compatible

---

## 📦 Requirements

Installed via `pip install -r requirements.txt`:

```text
Flask==2.3.2
Flask-MySQLdb==1.0.1
pandas==2.0.3
scikit-learn==1.2.2
numpy==1.24.3
Jinja2==3.1.2
Werkzeug==2.3.6
click==8.1.3
itsdangerous==2.1.2
MarkupSafe==2.1.3
flask_wtf
mysql-connector-python
openpyxl
email_validator
Flask-Bcrypt
Flask-Mail
gunicorn==23.0.0
```

---

## 📂 Project Structure

```
job-recommender/
├── app/
│   ├── __init__.py         # Flask app factory
│   ├── models/             # ML model, job matching logic
│   ├── templates/          # Jinja2 HTML templates
│   ├── static/             # CSS, JS, assets
│   ├── routes/             # Flask blueprints (auth, profile, jobs)
│   └── utils/              # Helper functions (email, validators)
├── uploads/                # Excel files or user resumes
├── requirements.txt
├── config.py               # App configurations
├── run.py                  # App entry point
└── README.md
```

---

## 🧠 How It Works

1. User signs up and fills in their skills.
2. The ML model compares user skills to job requirements.
3. Recommended jobs are ranked and shown using cosine similarity.
4. Admins can manage job listings and monitor user behavior.

---

## 🛠️ Setup & Usage

### 1. Clone and set up the project

```bash
git clone https://github.com/your-username/job-recommender.git
cd job-recommender
```

### 2. Create virtual environment

```bash
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set up your MySQL database

- Import the provided SQL schema (if any)
- Update credentials in `config.py`

### 5. Run the app

```bash
python run.py
```

Go to `http://127.0.0.1:5000` in your browser.

---

## 📬 Email Configuration

Set the following in your `.env` or `config.py`:

```python
MAIL_SERVER = 'smtp.gmail.com'
MAIL_PORT = 587
MAIL_USE_TLS = True
MAIL_USERNAME = 'your_email@gmail.com'
MAIL_PASSWORD = 'your_app_password'
```

---

## ⚡ Deployment

Deployable using Gunicorn:

```bash
gunicorn -w 4 run:app
```

Optional: Use Nginx + Gunicorn for full production setup.

---

## ✅ TODOs

- [ ] Admin dashboard with analytics
- [ ] API for mobile integration
- [ ] Resume parsing for auto skill detection

---

## 📄 License

Licensed under the [MIT License](LICENSE).

---

## 🙌 Credits

- Flask Team
- scikit-learn Contributors
- Bootstrap (for UI, if used)
- Community tutorials that inspired this
