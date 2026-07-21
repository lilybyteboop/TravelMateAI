# ✈️ TravelMate AI

An AI-powered travel assistant built using **Python**, **Groq API**, and **Tool Calling**. TravelMate AI demonstrates how Large Language Models (LLMs) can interact with external Python functions (tools) to provide real-time travel assistance instead of only generating text.

---

## 🌟 Features

TravelMate AI can:

- 🌤️ Check the weather for a city
- ✈️ Search available flights
- 🏨 Recommend hotels
- 📍 Suggest popular tourist attractions
- 🤖 Automatically choose the correct tool using AI Tool Calling

---

## 📸 Demo

Example:

```
You: What are the best hotels in Bangalore?

TravelMate AI:

Here are some recommended hotels in Bangalore:

⭐ Skyline Suites
Rating: 4.5
Price: ₹3800/night
```

---

## 🛠️ Tech Stack

- Python 3
- Groq API
- OpenAI Python SDK
- Python Dotenv
- JSON

---

## 📂 Project Structure

```
TravelMate_AI/
│
├── main.py
├── requirements.txt
├── .env.example
├── README.md
```

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/TravelMate-AI.git
cd TravelMate-AI
```

### 2. Create a virtual environment

Windows

```bash
python -m venv venv
```

Activate it

```bash
venv\Scripts\activate
```

Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Create a `.env` file

Create a file named

```
.env
```

Add your Groq API Key

```env
GROQS_API_KEY=your_api_key_here
```

> Never upload your API key to GitHub.

---

## ▶️ Running the Project

Run

```bash
python main.py
```

Example questions

```
What's the weather in Goa?

Find flights to Delhi.

Suggest hotels in Mumbai.

What are the tourist attractions in Bangalore?
```

---

## 🧠 How It Works

The application uses **Tool Calling**.

Instead of generating every response itself, the AI can invoke Python functions whenever external information is required.

Available tools include:

- `get_weather()`
- `search_flights()`
- `find_hotels()`
- `get_attractions()`

The workflow is:

```
User Question
      │
      ▼
Groq Llama 3.3 70B
      │
Chooses Appropriate Tool
      │
      ▼
Python Function Executes
      │
      ▼
Result Returned to AI
      │
      ▼
Natural Language Response
```

---

## 📚 Sample Database

The project contains sample travel data for:

- Delhi
- Mumbai
- Bangalore
- Goa

including:

- Weather
- Flight Information
- Hotel Listings
- Tourist Attractions

---

## 📦 Dependencies

```
openai==2.45.0
python-dotenv==1.2.2
```

---

## 🎯 Learning Objectives

This project demonstrates:

- AI Tool Calling
- Function Calling
- Working with Groq API
- Python Dictionaries as a Database
- Environment Variables
- API Integration
- Prompt Engineering
- Building AI Agents

---

## 🔮 Future Improvements

- Live Weather API
- Real Flight Search APIs
- Hotel Booking Integration
- Google Maps Support
- Currency Conversion
- Travel Budget Planner
- Streamlit Web Interface
- Multi-language Support
- Voice Assistant

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

Feel free to fork the repository and submit a pull request.

---

## 📄 License

This project is intended for educational purposes.

---

## 👨‍💻 Author

**Lily Elizabeth**

MCA Student • AI & Data Science Enthusiast

Built as part of an AI Agent Workshop using **Groq API** and **Python Tool Calling**.
