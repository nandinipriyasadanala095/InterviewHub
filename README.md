# InterviewHub

A comprehensive web application designed to help users prepare for interviews through interactive chat, question bank access, and PDF-based Q&A generation.

---

## 🌟 Features

### 1. Interactive Chat (AI-Powered)
- Real-time conversation with an AI assistant
- Context-aware responses for interview preparation
- Supports multiple interview domains
- Powered by Groq AI API

### 2. Question Bank (Q-Bank)
- Categorized interview questions
- Detailed answers and explanations
- Covers topics such as:
  - Python Programming
  - Object-Oriented Programming (OOP)
  - Machine Learning
  - Data Structures & Algorithms
  - And more...

### 3. PDF Question Generator
- Upload PDF documents to automatically generate interview questions and answers.
- Extracts important information from documents.
- Useful for learning from research papers, notes, and documentation.

### 4. Notes System
- Personal note-taking functionality
- Notes are associated with usernames
- Persistent storage using MongoDB
- Accessible across all pages
- Download notes as a `.txt` file with timestamps

---

## 🛠️ Technology Stack

- **Backend:** Python, Flask
- **Frontend:** HTML, CSS, JavaScript
- **Database:** MongoDB
- **AI Integration:** Groq API
- **PDF Processing:** Custom PDF processing pipeline

---

## 📋 Prerequisites

Before running the project, install:

- Python 3.12 or above
- MongoDB
- Groq API Key

Install all required packages using:

```bash
pip install -r requirements.txt
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/nandinipriyasadanala095/InterviewHub.git
cd InterviewHub
```

### 2. Create a virtual environment

Windows

```bash
python -m venv venv
venv\Scripts\activate
```

Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Create a `.env` file

```env
FLASK_SECRET_KEY=your_secret_key
GROQ_API_KEY=your_groq_api_key
MONGO_URI=your_mongodb_connection_string
```

---

## 🚀 Running the Application

Start the Flask server:

```bash
python main.py
```

Then open:

```
http://localhost:5000
```

---

## 📁 Project Structure

```text
InterviewHub/
│
├── main.py
├── src/
│   ├── chat.py
│   ├── qbank.py
│   ├── generator.py
│   └── notes.py
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── qbank.html
│   └── pdfqa.html
│
├── static/
│
├── requirements.txt
├── README.md
└── .env
```

---

## 💡 Usage

### 💬 AI Chat

- Open the home page
- Select your interview type
- Optionally enter the company and role
- Chat with the AI assistant

### 📚 Question Bank

- Open the **Q-Bank**
- Choose a topic
- Browse interview questions and answers

### 📄 PDF Q&A Generator

- Navigate to **PDF QA**
- Upload a PDF
- Wait for the application to generate questions
- Review the generated Q&A

### 📝 Notes

- Click the sticky note icon
- Enter your username
- Create, edit, delete, or download notes
- Notes remain available across sessions

---

## 🔒 Security

- Secure MongoDB data storage
- Environment variables for sensitive keys
- Input validation and sanitization
- File upload restrictions

---

## 🙏 Acknowledgments

- Flask
- MongoDB
- Groq
- Font Awesome
- Bootstrap Icons

---

## 👩‍💻 Author

**Nandini Priya**

GitHub: https://github.com/nandinipriyasadanala095
