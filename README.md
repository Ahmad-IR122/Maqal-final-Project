# 🌐 Maqal Panorama

**Maqal Panorama** is a Palestinian digital platform for publishing and discovering articles across a wide range of fields including technology, education, health, culture, business, sports, travel, food, and politics.

The name combines:

- **"Maqal" (مقال — Article):** representing the core purpose of the platform — written expression.
- **"Panorama":** symbolizing a wide, inclusive, and transparent view of Palestinian reality.

Our goal is to foster dialogue between writers and readers, spread knowledge, and celebrate the richness of Palestinian culture — all while contributing to a more aware and progressive society.

---

## ✨ Features

- **Role-based access** — Three user roles: Reader, Author, and Admin, each with distinct permissions.
- **Article management** — Authors can create, edit, and delete rich-text articles with CKEditor.
- **Categories** — Articles are organized into categories (Technology, Health, Education, Lifestyle, Business, Sports, Travel, Food, Politics).
- **Bookmarks** — Readers can save articles for later reading.
- **Likes & Comments** — Readers can like and comment on articles.
- **Search** — Full-text search across articles.
- **Featured articles** — Admins can mark articles as featured on the homepage.
- **Author profiles** — Browse a list of authors and their published works.
- **Authentication** — Email-based sign-up with account activation via email, password reset, and password change flows.
- **REST API** — JSON endpoints for article listing, powered by Django REST Framework.
- **Admin panel** — Full Django admin interface for platform management.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | [Django 5.2](https://www.djangoproject.com/) |
| Database | SQLite (development) |
| Rich Text Editor | [CKEditor](https://ckeditor.com/) with file upload support |
| REST API | [Django REST Framework](https://www.django-rest-framework.org/) |
| CORS | [django-cors-headers](https://github.com/adamchainz/django-cors-headers) |
| Frontend | Bootstrap 5 + Django HTML templates |
| Auth | Custom `AbstractBaseUser` with email login + email activation |

---

## 📁 Project Structure

```
Maqal-Panorama-final-Project/
└── backend/
    └── finalProject/
        ├── manage.py
        ├── finalProject/          # Django project settings & root URLs
        │   ├── settings.py
        │   ├── urls.py
        │   ├── wsgi.py
        │   └── asgi.py
        ├── polls/                 # Main application
        │   ├── models.py          # User, Article, Category, Comments, Likes, BookMarks, Tag
        │   ├── views.py           # All class-based and function-based views
        │   ├── urls.py            # URL routing
        │   ├── serializers.py     # DRF serializers
        │   ├── form.py            # Django forms
        │   ├── tokens.py          # Email activation tokens
        │   ├── admin.py           # Admin registrations
        │   ├── api/               # REST API views
        │   ├── templates/         # HTML templates
        │   └── migrations/        # Database migrations
        ├── static/                # Static assets (CSS, JS, images)
        └── media/                 # User-uploaded files (generated at runtime)
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- `pip`

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Ahmad-IR122/Maqal-Panorama-final-Project.git
cd Maqal-Panorama-final-Project/backend/finalProject

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate       # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up environment variables (see section below)
cp .env.example .env            # then edit .env with your values

# 5. Apply database migrations
python manage.py migrate

# 6. Create a superuser (admin account)
python manage.py createsuperuser

# 7. Collect static files
python manage.py collectstatic --no-input

# 8. Start the development server
python manage.py runserver
```

The application will be available at `http://127.0.0.1:8000/`.

---

## ⚙️ Environment Variables

Create a `.env` file inside `backend/finalProject/` with the following variables:

```env
SECRET_KEY=your-django-secret-key

# Email settings (required for account activation and password reset)
EMAIL_HOST=smtp.your-email-provider.com
EMAIL_PORT=587
EMAIL_HOST_USER=your-email@example.com
EMAIL_HOST_PASSWORD=your-email-password
EMAIL_USE_TLS=True
```

---

## 🔑 User Roles

| Role | Permissions |
|---|---|
| **Reader** | Sign up, browse articles, like, comment, bookmark |
| **Author** | All Reader permissions + create, edit, and delete own articles |
| **Admin** | Full access via Django admin panel; manage all content and users |

---

## 🌐 Key URLs

| URL | Description |
|---|---|
| `/` | Homepage with featured and latest articles |
| `/about/` | About page |
| `/article/list/` | Full article listing |
| `/article/create/` | Create a new article (Authors only) |
| `/article/detail/<id>/` | Article detail page |
| `/article/categories/` | Browse all categories |
| `/authors/list` | Browse all authors |
| `/search/` | Search results |
| `/signup/` | Reader registration |
| `/api/card/` | REST API — list of articles (JSON) |
| `/admin/` | Django admin panel |
