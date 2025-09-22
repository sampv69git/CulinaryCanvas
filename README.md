### A full-featured recipe blog website using Django, enabling users to create, share, and discover new recipes.

# Django Blog Platform

> A robust and scalable blog application built with Python and Django. This platform allows users to register, create, and manage their own blog posts in a clean, modern interface.

This project serves as a complete, full-featured blog website where users can sign up, log in, create their own posts, and interact with content from others. It is built following Django's best practices, featuring a modular app-based structure for maintainability and scalability.

## ✨ Key Feature:

- **User Authentication**: Secure user registration, login, and logout functionality.
- **Profile Management**: Users can create and update their profiles.
- **Full CRUD Functionality**: Users can Create, Read, Update, and Delete their own blog posts.
- **Static & Media File Handling**: Efficiently serves static assets (CSS, JS) and handles user-uploaded images for posts and profiles.
- **Admin Interface**: Utilizes Django's built-in admin panel for powerful site management.
- **Modular Design**: Organized into distinct `blog` and `users` apps for clear separation of concerns.

## 🛠️ Tech Stack:

- **Backend Language**: **Python** `3.8+`
- **Web Framework**: **Django**
- **Database**: **SQLite 3** (Default development database)
- **Frontend**: **HTML5** & **CSS3** (served via Django Templates)
- **File Serving**: Django Static & Media Files management

## 🚀 Getting Started:

To get a local copy up and running, follow these simple steps.

### Prerequisites

Make sure you have the following installed on your system:
- Python (version 3.8 or higher)
- `pip` (Python package installer)
- `virtualenv` (recommended for creating isolated Python environments)

### Installation & Setup

1.  **Clone the repository:**
    ```sh
    git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
    cd your-repository-name
    ```

2.  **Create and activate a virtual environment:**
    ```sh
    # For macOS/Linux
    python3 -m venv venv
    source venv/bin/activate

    # For Windows
    python -m venv venv
    .\venv\Scripts\activate
    ```

3.  **Install the required dependencies:**
    *(Note: This project assumes you have a `requirements.txt` file. If not, you can create one with `pip freeze > requirements.txt`)*
    ```sh
    pip install -r requirements.txt
    ```

4.  **Apply database migrations:**
    This will create the necessary database tables (like `users`, `posts`, etc.) based on your models.
    ```sh
    python manage.py migrate
    ```

5.  **Create a superuser:**
    This will allow you to access the Django admin panel.
    ```sh
    python manage.py createsuperuser
    ```
    Follow the prompts to create your admin username and password.

## 🔧 Usage

1.  **Run the development server:**
    ```sh
    python manage.py runserver
    ```

2.  **Open the application:**
    Navigate to `http://127.0.0.1:8000/` in your web browser.

3.  **Access the Admin Panel:**
    Navigate to `http://127.0.0.1:8000/admin/` and log in with the superuser credentials you created.

## 📁 Project Structure

The project is organized into a modular structure for better maintainability:
```
your-repository-name/
├── .gitignore
├── db.sqlite3            # Development database file
├── manage.py             # Django's command-line utility
├── requirements.txt      # Project dependencies
|
├── project_name/         # Main project configuration folder
│   ├── init.py
│   ├── settings.py
│   ├── urls.py
│   └── ...
|
├── blog/                 # App for managing blog posts
│   ├── migrations/
│   ├── init.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
|
├── users/                # App for managing users, profiles, and authentication
│   ├── migrations/
│   └── ...               # (Similar structure to the blog app)
|
├── templates/            # Directory for all HTML templates
│   ├── base.html
│   └── ...
|
├── static/               # Directory for static files (CSS, JS, images)
│   └── css/
│       └── style.css
|
└── media/                # Directory for user-uploaded files (e.g., profile pictures)

```
