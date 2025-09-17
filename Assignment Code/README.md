# Automated API Testing for User Authentication

## 📌 Project Overview

This project automates the testing of a user authentication API using **Postman** and **Java (RestAssured)**. The API under test is hosted on the public demo site [reqres.in](https://reqres.in/). The test suite validates login functionality by simulating various user login scenarios.

---

## ✅ Test Scenarios Implemented

### 1. **Valid Login**
- **Request Type:** `POST`
- **Endpoint:** `/api/login`
- **Body:**
```json
{
  "email": "eve.holt@reqres.in",
  "password": "cityslicka"
}
Expected Result:

Status code: 200 OK

Response contains a token

2. Invalid Login
Request Type: POST

Body:

json
Copy code
{
  "email": "wrong.email@reqres.in",
  "password": "wrongpassword"
}
Expected Result:

Status code: 400 Bad Request

Error message: "error": "user not found"

3. Missing Password
Body:

json
Copy code
{
  "email": "eve.holt@reqres.in"
}
Expected Result:

Status code: 400 Bad Request

Error: "Missing password"

4. Missing Email
Body:

json
Copy code
{
  "password": "cityslicka"
}
Expected Result:

Status code: 400 Bad Request

Error: "Missing email or username"

🧪 Tools & Technologies
Postman for API testing

Postman Test Scripts (JavaScript)

Postman Collection Runner

Java with RestAssured (alternative automation)

Optional: CSV data file for data-driven testing

📂 Project Structure
bash
Copy code
/project-root
│
├── Postman_Collection.json        # All 4 test cases in Postman
├── TestData.csv                   # CSV file for data-driven testing (optional)
├── README.md                      # You're here
└── GrowAI.java                    # Java automation using RestAssured