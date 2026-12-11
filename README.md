🏦 BankBot AI – Smart Banking Assistant

An AI-powered banking assistant built with Python, Streamlit, and Ollama (Llama 3). BankBot AI helps users explore banking-related information, interact with an AI banking assistant, and calculate loan EMIs through a simple web interface.

🚀 Features

- 🤖 AI Banking Assistant: Answers banking-related questions using the Llama 3 model through Ollama.
- 📚 Banking Knowledge Library: Provides predefined banking definitions from a JSON knowledge base.
- 🔍 Domain Filtering: Restricts AI responses to banking-related questions.
- 💬 Chat History: Maintains conversation history during the session.
- 📜 Search History: Keeps track of previously asked questions.
- 💰 EMI Calculator: Calculates monthly loan installments based on loan amount, interest rate, and tenure.
- 🎨 Interactive Interface: Built with Streamlit and a custom background.

🛠️ Technologies Used

Technology| Purpose
Python| Core programming language
Streamlit| Web application interface
Ollama| Local AI model integration
Llama 3| Language model
JSON| Banking knowledge storage
HTML & CSS| Interface styling

📂 Project Structure

BankBot_AI_Chatbot/
│
├── app.py
├── banking_library.json
├── background.jpg
├── LICENSE
└── README.md

⚙️ Installation and Setup

1. Clone the repository

git clone https://github.com/vaishnav-sudheer/BankBot_AI_Chatbot.git

2. Navigate to the project directory

cd BankBot_AI_Chatbot

3. Install Python dependencies

pip install streamlit ollama

4. Install and configure Ollama

Install Ollama from:

https://ollama.com/

Download the Llama 3 model:

ollama pull llama3

Ensure the Ollama service is running before starting the application.

5. Run the application

streamlit run app.py

The application will open in your browser.

💰 EMI Calculator

The application includes an EMI calculator that accepts:

- Loan Amount
- Annual Interest Rate
- Loan Tenure in Years

It calculates the monthly Equated Monthly Installment (EMI).

🎯 Project Objective

The objective of this project is to explore the integration of locally running AI language models with Python-based web applications to build an interactive banking information assistant.

👨‍💻 Developer

Vaishnav Sudheer Mullappilly

Electronics and Communication Engineering Undergraduate

- GitHub: "@vaishnav-sudheer" (https://github.com/vaishnav-sudheer)
- LinkedIn: "Vaishnav Sudheer Mullappilly" (https://www.linkedin.com/in/vaishnav-sudheer-mullappilly-5808ab423/)

📄 License

This project is licensed under the MIT License.
