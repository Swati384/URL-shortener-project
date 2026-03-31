
# 🔗 Smart URL Shortener with Analytics

A **production-ready**, full-stack URL shortener with **advanced analytics**, built with Flask, Python, and modern web technologies.

![Python 3.11](https://img.shields.io/badge/Python-3.11-blue)
![Flask 3.0](https://img.shields.io/badge/Flask-3.0-green)
![License MIT](https://img.shields.io/badge/License-MIT-yellow)

---

## ✨ Features

### Core Features

* ✅ **URL Shortening**: Convert long URLs into short, memorable links
* ✅ **Custom Short Codes**: Create personalized short URLs
* ✅ **Click Tracking**: Track clicks and engagement per link
* ✅ **Analytics Dashboard**: Beautiful dashboard with interactive charts
* ✅ **QR Code Generation**: Automatically generate QR codes for every short URL
* ✅ **Link Expiry**: Set expiration dates for time-sensitive links
* ✅ **URL Validation**: Robust URL validation before shortening
* ✅ **Collision Prevention**: Unique short code generation with collision detection

### Technical Features

* 🚀 **RESTful API**: Full API for easy integration
* 📊 **Real-time Analytics**: Track clicks, creation dates, and more
* 🎨 **Modern UI**: Responsive design with Tailwind CSS
* 🔒 **Secure**: Input validation, error handling, and safe redirects
* 📱 **Mobile Responsive**: Works perfectly on all devices
* ⚡ **Fast & Efficient**: Optimized database queries
* 🎯 **Production Ready**: Includes deployment configs for Render, Railway, Heroku, and PythonAnywhere

---

## 📁 Project Structure

```
url-shortener/
│
├── app.py                      # Main Flask application
├── requirements.txt            # Python dependencies
├── Procfile                    # Render deployment config
├── runtime.txt                 # Python version
├── .env.example                # Environment variables template
├── .gitignore                  # Git ignore rules
├── setup.bat                   # Windows setup script
├── README.md                   # This file
│
├── templates/                  # HTML templates
│   ├── index.html              
│   ├── dashboard.html          
│   ├── 404.html                
│   ├── expired.html            
│   └── 500.html                
│
├── static/                     # Static assets
│   ├── css/
│   └── js/
│
└── instance/                   # Instance-specific files
    └── urls.db                 # SQLite database (auto-generated)
```

---

## 🚀 Quick Start

### Prerequisites

* Python 3.8+ (recommended: 3.11)
* pip (Python package manager)
* Git (optional)

### Installation Steps

#### 1️⃣ Clone or Download

```bash
# Clone via Git
git clone https://github.com/yourusername/url-shortener.git
cd url-shortener

# OR download ZIP and extract
```

#### 2️⃣ Set Up Project (Windows)

**Easy Method:**

```cmd
setup.bat
```

**Manual Method:**

```bash
mkdir templates static
# Copy template HTML files into templates/
pip install -r requirements.txt
```

#### 3️⃣ Configure Environment Variables

```bash
copy .env.example .env
# Edit .env to set SECRET_KEY and other configs
```

#### 4️⃣ Run the Application

```bash
python app.py
```

Visit **[http://localhost:5000](http://localhost:5000)**

---

## 📖 Usage Guide

### Creating a Short URL

1. Open `http://localhost:5000`
2. Enter your long URL
3. (Optional) Enter custom short code (3–20 chars)
4. (Optional) Set expiry
5. Click **Shorten URL**
6. Copy your short URL or QR code

### Viewing Analytics

* Dashboard displays:

  * Total URLs
  * Total clicks
  * Custom URLs
  * Average clicks per URL
* Charts:

  * Top 5 clicked URLs
  * URL creation timeline
* Full table of URLs with actions: copy, delete

### API Endpoints

* **POST /api/shorten** – Shorten URL
* **GET /api/stats** – Get all URLs (paginated)
* **GET /api/stats/<short_code>** – URL-specific stats
* **DELETE /api/delete/<short_code>** – Delete URL
* **GET /<short_code>** – Redirect to original URL

*(See original README for full request/response examples)*

---

## 🗄️ Database Schema

```sql
CREATE TABLE urls (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    original_url TEXT NOT NULL,
    short_code VARCHAR(10) UNIQUE NOT NULL,
    custom_code BOOLEAN DEFAULT FALSE,
    clicks INTEGER DEFAULT 0,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    expires_at DATETIME NULL
);

CREATE INDEX idx_short_code ON urls(short_code);
```

---

## 🌐 Deployment

Supports **Render, Railway, Heroku, PythonAnywhere**.

* Set environment variables like `SECRET_KEY`
* Use `gunicorn` for production

---

## 🧪 Testing

```bash
# Shorten URL
curl -X POST http://localhost:5000/api/shorten \
  -H "Content-Type: application/json" \
  -d '{"url":"https://google.com"}'

# Redirect
curl -L http://localhost:5000/<short_code>

# View stats
curl http://localhost:5000/api/stats
```

---

## 🔧 Configuration

* `.env` file controls SECRET_KEY, FLASK_ENV, DB path, HOST, PORT
* Customize:

  * Short code length in `app.py`
  * Database type (PostgreSQL instead of SQLite)
  * Rate limiting with Flask-Limiter

---

## 📊 Features Explained

* **URL Validation** – Checks URL format and protocol
* **Short Code Generation** – Random alphanumeric + collision prevention
* **Click Tracking** – Real-time, session-safe click counts
* **QR Code Generation** – Base64 PNG, downloadable
* **Link Expiry** – 1 day to 1 year, with expiry page
* **Analytics Dashboard** – Charts + sortable tables + export-ready

---

## 🐛 Troubleshooting

* `ModuleNotFoundError` → `pip install -r requirements.txt`
* `sqlite3.OperationalError` → Initialize DB with `db.create_all()`
* Templates not found → Ensure templates exist and are correctly named
* Port 5000 in use → Kill process or change port
* QR code issues → Reinstall Pillow

---

## 🤝 Contributing

1. Fork repo → create branch → commit → push → PR
2. All contributions welcome!

---

## 📄 License

**MIT License** – See full license in original README

---

## 🙏 Acknowledgments

* Flask, Tailwind CSS, Chart.js, QRCode, Font Awesome

---

## 🚀 Next Features

* User authentication & personal dashboards
* Bulk URL shortening
* Advanced analytics (geolocation, devices)
* Password-protected links
* Domain customization
* CSV/PDF export
* Browser extension

---

## ⭐ Star This Project

If helpful, please **⭐ star** on GitHub to support!

**Built with ❤️ using Flask & Python. Happy URL Shortening! 🔗✨**

