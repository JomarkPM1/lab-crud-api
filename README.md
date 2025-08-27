📚 Student & Course API

A simple RESTful API built with Node.js, Express, and MySQL to manage students and courses in a school system.

---

⚙️ Setup Instructions

1. Clone the Repository
git bash terminal:
git clone https://github.com/yourusername/student-course-api.git
cd student-course-api

2. Install Dependencies
git bash terminal:
npm install

3. Configure Environment Variable
Create a .env file in the root directory and add your database credentials

DB_HOST=localhost
DB_USER=esample
DB_PASSWORD=yourpassword
DB_NAME=school_db
PORT=3000

4. Start the Server

git bash terminal:
npm run dev

Health Check:
Browser: http://localhost:3000/api/health
Postman: GET /api/health

📡 API Endpoints

👨‍🎓 Students
| Method | Endpoint | Description | 
| GET | /api/students | Get all students | 
| GET | /api/students/:id | Get student by ID | 
| POST | /api/students | Create a new student | 
| PUT | /api/students/:id | Update student by ID | 
| DELETE | /api/students/:id | Delete student by ID | 


📘 Courses
| Method | Endpoint | Description | 
| GET | /api/courses | Get all courses | 
| GET | /api/courses/:id | Get course by ID | 
| POST | /api/courses | Create a new course | 
| PUT | /api/courses/:id | Update course by ID | 
| DELETE | /api/courses/:id | Delete course by ID | 

📌 Notes
- Ensure your MySQL server is running and the database exists.
- Use Postman to test the endpoints.