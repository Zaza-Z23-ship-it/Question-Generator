# 🤖 AI Question Generator

An AI-powered Question Generator built with **FastAPI**, **HTML**, and **CSS**. This application allows users to generate exam or quiz questions by entering a subject, a specific topic, and the number of questions they want.

The application uses the **Google Gemini API** to generate high-quality, relevant questions.

---

## 📸 Features

- Generate AI-powered questions instantly
- Simple and clean user interface
- Choose any subject and topic
- Specify the number of questions
- Built with FastAPI for fast performance
- Responsive design

---

## 🛠️ Technologies Used

- Python
- FastAPI
- HTML5
- CSS3
- Google Gemini API
- Requests
- Python Dotenv

---

## 📁 Project Structure

```text
QuestionGenerator/
│
├── main.py
├── .env
├── requirements.txt
│
└── static/
    ├── index.html
    └── style.css
```

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/question-generator.git
cd question-generator
```

---

### 2. Create a virtual environment

**Windows**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS/Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

---

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Or install manually:

```bash
pip install fastapi uvicorn google-generativeai python-dotenv python-multipart requests
```

---

### 4. Configure your API Key

Create a file named `.env` in the project root.

```text
GEMINI_API_KEY=YOUR_API_KEY_HERE
```

You can get a free API key from:

https://aistudio.google.com/

---

### 5. Run the application

```bash
uvicorn main:app --reload
```

---

### 6. Open your browser

Visit:

```
http://127.0.0.1:8000
```

---

## 💻 How to Use

1. Enter a **Subject** (e.g. Mathematics, Biology, Computer Science).
2. Enter a **Topic** (e.g. Algebra, Genetics, Networking).
3. Select the number of questions to generate.
4. Click **Generate Questions**.
5. View the AI-generated questions instantly.

---

## 📌 Example

**Subject**

```
Computer Science
```

**Topic**

```
Data Structures
```

**Number of Questions**

```
5
```

The application will generate five relevant questions based on your input.

---

## 🔧 Future Improvements

- Download questions as PDF
- Download questions as Word document
- Multiple-choice question generation
- Difficulty levels (Easy, Medium, Hard)
- User authentication
- Save generated questions
- Question history
- Dark mode

---

## 👩‍💻 Author

**Zulaiha**

Built with ❤️ using FastAPI and Google Gemini AI.

---

## 📄 License

This project is open-source and available under the MIT License.
