📘 MCQ Generator using Gemini + Flask

This project is a Flask web application that generates Multiple Choice Questions (MCQs) from uploaded study material. It uses Google Gemini API to create questions from PDF, DOCX, or TXT files and allows you to download the generated MCQs in TXT or PDF format.

🚀 Features

📂 Upload PDF / DOCX / TXT files

🤖 Generate AI-powered MCQs using Gemini

📑 Supports downloading results as TXT and PDF

🌐 Simple web interface built with Flask

⚡ Lightweight and easy to run locally

🛠️ Tech Stack

Backend: Flask (Python)

AI Model: Gemini (via google-generativeai)

File Handling: pdfplumber, python-docx, fpdf

Frontend: HTML (Jinja2 templates)

📦 Installation

Clone the repository git clone https://github.com/your-username/mcq-generator.git cd mcq-generator

Create virtual environment (optional but recommended) python -m venv venv source venv/bin/activate # On Linux/Mac venv\Scripts\activate # On Windows

Install dependencies pip install -r requirements.txt

Set up Gemini API Key

Get your API key from Google AI Studio .

Open app.py and replace:

genai.configure(api_key="YOUR_GEMINI_API_KEY")

with your actual key.

Alternatively, you can export it as an environment variable:

export GEMINI_API_KEY="your_api_key" # Linux/Mac set GEMINI_API_KEY=your_api_key # Windows

And update app.py:

genai.configure(api_key=os.getenv("GEMINI_API_KEY"))

▶️ Running the App python app.py

Open your browser at: 👉 http://127.0.0.1:5000/




MCQ
Question: What is the capital of France? A) Berlin B) Paris C) Rome D) Madrid Correct Answer: B

🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you’d like to improve.

📄 License

This project is licensed under the MIT License – see the LICENSE file for details.
