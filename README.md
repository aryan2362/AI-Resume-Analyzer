# 📄 AI Resume Analyzer

An AI-powered Resume Analyzer built using React.js, Node.js, Express.js, MongoDB, and AI/NLP technologies. This application helps users analyze their resumes, identify strengths and weaknesses, receive improvement suggestions, and optimize resumes for Applicant Tracking Systems (ATS).

---

## 🚀 Features

### Resume Upload

* Upload Resume in PDF Format
* Resume Parsing and Text Extraction
* Instant Resume Analysis

### AI-Powered Analysis

* ATS Compatibility Score
* Skills Detection
* Missing Skills Identification
* Resume Strength Analysis
* Improvement Suggestions
* Keyword Optimization Recommendations

### User Features

* User Registration & Login
* Secure Authentication
* Resume History Tracking
* Personalized Feedback Reports

### Dashboard

* Resume Analysis Results
* Score Visualization
* Recommendations Section
* Resume Management

---

## 🛠️ Tech Stack

### Frontend

* React.js
* React Router DOM
* Axios
* CSS / Tailwind CSS

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Authentication

* JWT (JSON Web Token)
* Bcrypt.js

### AI & Resume Processing

* OpenAI API / Gemini API (if used)
* PDF Parser
* NLP Libraries

### Other Libraries

* Multer
* dotenv
* cors
* nodemon

---

## 📂 Project Structure

```text
AI-Resume-Analyzer
│
├── client
│   ├── public
│   ├── src
│   │   ├── components
│   │   ├── pages
│   │   ├── services
│   │   ├── App.jsx
│   │   └── main.jsx
│
├── server
│   ├── controllers
│   ├── models
│   ├── routes
│   ├── middleware
│   ├── utils
│   └── server.js
│
├── uploads
├── package.json
└── README.md
```

---

## ✨ Key Features

* AI-Based Resume Evaluation
* ATS Score Generation
* Resume Keyword Analysis
* Skill Gap Detection
* Resume Improvement Suggestions
* Authentication System
* Secure File Upload
* Responsive UI Design

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/your-username/ai-resume-analyzer.git
```

### Navigate to Project Directory

```bash
cd ai-resume-analyzer
```

### Install Frontend Dependencies

```bash
cd client
npm install
```

### Install Backend Dependencies

```bash
cd ../server
npm install
```

---

## 🔑 Environment Variables

Create a `.env` file inside the server folder.

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

OPENAI_API_KEY=your_openai_api_key
```

or

```env
GEMINI_API_KEY=your_gemini_api_key
```

---

## ▶️ Running the Application

### Start Backend

```bash
cd server
npm start
```

### Start Frontend

```bash
cd client
npm run dev
```

Frontend:

```text
http://localhost:5173
```

Backend:

```text
http://localhost:5000
```

---

## 📸 Screenshots

### Home Page

(Add Screenshot Here)

### Resume Upload Page

(Add Screenshot Here)

### Analysis Dashboard

(Add Screenshot Here)

### ATS Score Report

(Add Screenshot Here)

---

## 🎯 Workflow

1. User registers or logs in.
2. User uploads a resume (PDF).
3. Resume text is extracted and processed.
4. AI analyzes the resume content.
5. ATS score and feedback are generated.
6. User receives recommendations for improvement.

---

## 📚 Learning Outcomes

Through this project, I gained hands-on experience in:

* MERN Stack Development
* AI API Integration
* Resume Parsing Techniques
* Authentication & Authorization
* File Upload Handling
* MongoDB Database Design
* RESTful API Development
* Frontend-Backend Communication
* Git & GitHub Version Control

---

## 🔮 Future Enhancements

* Job Description Matching
* Multiple Resume Templates
* Resume Builder Feature
* Cover Letter Generator
* Interview Question Generator
* Resume Version Management
* Advanced ATS Analysis
* Export Reports as PDF

---

## 👨‍💻 Author

**Aaryan**

* GitHub: https://github.com/aryan2362

---

## ⭐ Support

If you found this project useful, please give it a star on GitHub and share your feedback.
