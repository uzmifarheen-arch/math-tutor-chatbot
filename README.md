# Math Tutor Chatbot
**Applying Generative AI & Prompt Engineering Concepts in Python**

### Project Overview
I have a background in Data Analysis and I actively volunteer to help elementary school students solve math problems. After completing the DeepLearning.AI Prompt Engineering course, I wanted to get hands-on experience and apply what I learned to a real-world concept. 

I created this interactive chatbot prototype to help kids in grades 3 to 6 practice basic arithmetic (addition, subtraction, multiplication, division) and simple linear algebra. Instead of just giving away the final answers, the chatbot acts like a real tutor—using a Socratic approach to break down problems step-by-step and keeping sentences short and simple so they are easy for a child to read.

> **Note:** This is a personal prototype built as a proof-of-concept to practice my skills. It is designed for interactive learning and portfolio demonstration rather than a production-ready application.

---

### How the Chatbot Handles Messages and Context
In the course, I learned how data and context move between the User, the System prompt, and the Large Language Model (LLM). Here is exactly how I set up the logic flow in this repository:

1. **Setting the System Rules:** The `tutor_system_instruction` prompt sets the rules for the AI's personality, telling it to be encouraging, use short vertical lines, and never give the final answer right away.
2. **Taking User Input:** The Python `input()` loop captures whatever the child types in real-time, whether it is a math step or a phrase like "I don't know."
3. **Building Chat Memory:** Every time the kid types something, it gets appended to a Python list called `messages`. This passes the whole conversation history back to the model so the AI remembers previous context and steps.
4. **Keeping the API Key Private:** Since this repository is public, I intentionally did not hardcode my Gemini API key into the script. Instead, I used `os.environ.get` to securely fetch the key from my computer's local environment.
5. **Displaying the AI Response:** The Gemini 2.0 Flash model processes the chat history against the system rules, prints a helpful hint for the child, and saves its own response back into the chat memory for the next turn.

---

### Tech Stack & Tools Used
* **Language:** Python 3
* **Environment:** Jupyter Notebook (`.ipynb`)
* **Framework:** OpenAI Python SDK Framework
* **LLM Engine:** Google Gemini 2.0 Flash API (via Gemini AI Studio)

---

### How to Run This Project Locally
To run this notebook on your own machine without exposing keys, follow these steps:

1. Save your Gemini API key from Google AI Studio to your local computer's environment variables:
   * **Mac/Linux Terminal:** `export GEMINI_API_KEY="your_actual_api_key_here"`
   * **Windows Command Prompt:** `set GEMINI_API_KEY="your_actual_api_key_here"`
2. Launch Jupyter Notebook from that same terminal window.
3. Open `math_tutor_bot.ipynb` and run the cells sequentially.
