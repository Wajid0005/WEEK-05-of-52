# 🤖 NLPApp: AI-Powered CLI Tool

![Python](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python&logoColor=white)
![NLP Cloud](https://img.shields.io/badge/API-NLP_Cloud-orange?style=for-the-badge)
![OOP](https://img.shields.io/badge/Concept-OOP-green?style=for-the-badge)

## 📌 Overview

**NLPApp** is a robust, menu-driven Python application that integrates advanced Generative AI capabilities using the **NLP Cloud API**. 

Built entirely in Python, this project demonstrates a deep implementation of **Object-Oriented Programming (OOP)** principles. It features a secure user authentication system (Registration & Login) that protects access to powerful NLP tools like text summarization and code generation.

## 🚀 Key Features

### 🔐 User Authentication System
Before accessing the AI tools, users must authenticate. This module uses an in-memory database structure and strict encapsulation.
* **Registration:** Allows new users to sign up with a name, email, and password (includes duplicate email checks).
* **Login:** Securely checks credentials before granting access.
* **Encapsulation:** Utilizes private attributes (e.g., `self.__database`) and private methods to secure user data within the class, preventing unauthorized external access.

### 🧠 AI Capabilities (Powered by NLP Cloud)
Once logged in, users can access three distinct Generative AI features:
1.  **📝 Text Summarization:** Condenses large paragraphs into concise summaries using the `gpt-oss-120b` model.
2.  **💻 Code Generation:** Generates Python code snippets based on natural language prompts (e.g., *"Write a Python code to print Hi Wajid"*).
3.  **📧 Email Intent Classification:** Analyzes email content to determine the underlying intent or category.

## 🛠️ Tech Stack & Concepts

* **Language:** Python 3.12
* **API Provider:** [NLP Cloud](https://nlpcloud.com/)
* **Libraries:** `nlpcloud`, `numpy`, `pandas`
* **Core Concepts:** * **OOP (Object-Oriented Programming):** The entire logic is encapsulated within the `NLPApp` class.
    * **Encapsulation:** Use of private methods (e.g., `__first_menu`, `__login`) to control the application flow and data security.

## ⚙️ Installation & Usage

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/yourusername/nlp-app.git](https://github.com/yourusername/nlp-app.git)
    ```

2.  **Install dependencies:**
    ```bash
    pip install nlpcloud pandas numpy
    ```

3.  **Set up your API Key:**
    * Get your free API key from [NLP Cloud](https://nlpcloud.com/).
    * Replace the placeholder in the code:
        ```python
        client = nlpcloud.Client("model-name", "YOUR_API_KEY", gpu=True)
        ```

4.  **Run the Application:**
    ```bash
    python main.py
    ```

## 🎓 Acknowledgements

This project was developed as part of my learning journey in **CampusX's DSMP 2.0 Mentorship Program**. A special thanks to the mentors for the in-depth guidance on Python OOP and Data Science foundations.

---
*Created with ❤️ by Wajid Iqbal*
