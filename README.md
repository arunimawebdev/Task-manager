# Task-manager
Full Stack Task Manager App – React &amp; Django REST


Task-manager/
├─ frontend/ # React app
├─ backend/ # Django REST API
├─ screenshots/ # Screenshots of the app
└─ README.md


## Features
- Add, edit, delete tasks
- Toggle tasks as completed or pending
- Search and filter tasks
- Priority labels (Low, Medium, High)
- Progress bar showing completion percentage
- Dark/Light mode toggle
- User authentication (Register/Login)



## Screenshots

### Dashboard
![Dashboard](screenshots/dashboard.jpeg)

### All Task
![All Task](screenshots/all task.jpeg)

### Login
![Login](screenshots/login.jpeg)

### Register
![Register](screenshots/register.jpeg)

### All Tasks
![All tasks](screenshots/all tasks.jpeg)

### Completed Tasks
![Completed tasks](screenshots/completed tasks.jpeg)

### darkmode
![darkmode](screenshots/darkmode.jpeg)

### Pending Tasks
![pending tasks](screenshots/pending tasks.jpeg)



Create a virtual environment (if not already):

python -m venv venv


Activate the environment:

Windows:

venv\Scripts\activate


Mac/Linux:

source venv/bin/activate


Install dependencies:

pip install -r requirements.txt


Apply migrations:

python manage.py migrate


Run the server:

python manage.py runserver


The API will be available at http://localhost:8000/.

Frontend Setup (React)

Navigate to the frontend folder:

cd frontend


Install dependencies:

npm install


Run the development server:

npm start
