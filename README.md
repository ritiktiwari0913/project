📚 Book Review Manager

A simple web application built using Django, Django REST Framework, and PostgreSQL/Supabase, where users can create, view, update, and delete book reviews.
The app also integrates with the Google Books API to fetch real-time book information and includes a ratings visualization chart using Chart.js.

🚀 Features
Feature	Description
CRUD API	Create, Read, Update, and Delete book reviews
PostgreSQL / Supabase Database	Stores review data persistently
Google Books API Integration	Fetch book details by title
Data Visualization	Bar chart showing count of reviews by rating
REST API	Built with Django REST Framework
Deployed Online	Accessible through a live public URL
🧱 Tech Stack

Backend: Python, Django, Django REST Framework

Database: PostgreSQL (or Supabase)

Frontend: HTML, CSS, JavaScript, Chart.js

External API: Google Books API

Deployment: Render / Railway / PythonAnywhere (any one)

📂 Project Structure
bookmanager/
│
├── bookmanager/            # Main Django project config
├── reviews/                # App containing model + API logic
├── templates/              # Frontend templates (Chart page)
├── static/                 # JS/CSS assets
├── requirements.txt
├── manage.py
└── README.md

⚙️ Setup Instructions
1. Clone the Repository
git clone https://github.com/your-username/book-review-manager.git
cd book-review-manager

2. Create Virtual Environment
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows

3. Install Dependencies
pip install -r requirements.txt

4. Configure Database

Create a .env file:

DB_NAME=your_db_name
DB_USER=your_username
DB_PASS=your_password
DB_HOST=your_db_host
DB_PORT=5432

5. Apply Migrations
python manage.py makemigrations
python manage.py migrate

6. Start Development Server
python manage.py runserver


Visit → http://127.0.0.1:8000/

🔥 API Endpoints
Method	Endpoint	Description
GET	/api/reviews/	List all book reviews
POST	/api/reviews/	Create a new review
GET	/api/reviews/<id>/	Get a specific review
PUT/PATCH	/api/reviews/<id>/	Update a review
DELETE	/api/reviews/<id>/	Delete a review
GET	/api/fetch-book-info/<book_title>/	Fetch book info from Google Books API
GET	/api/report/ratings/	Return rating count for Chart.js
📊 Data Visualization Page

Visit:

/ratings-chart/


This page makes a request to /api/report/ratings/ and displays a bar chart of ratings using Chart.js.

🌍 Deployment Instructions (Render Example)

Push your code to GitHub (Public Repo).

Create an account at https://render.com/

Click New → Web Service.

Select your GitHub repository.

Set Build Command:

pip install -r requirements.txt


Set Start Command:

gunicorn bookmanager.wsgi


Add environment variables under Render → Environment → Add Variable.

Click Deploy.

Run migrations from Render Shell:

python manage.py migrate
