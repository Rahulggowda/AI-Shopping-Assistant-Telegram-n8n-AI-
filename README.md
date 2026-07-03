# 📚 AI Learning Path Generator

An AI-powered **Learning Path Generator** built with **n8n** that automatically creates personalized learning roadmaps based on a user's learning goal. The workflow researches relevant resources, generates a structured learning plan, stores it in Google Docs, and schedules daily learning sessions in Google Calendar.

This project demonstrates how workflow automation and generative AI can be combined to create a smart educational assistant.

---

## 🚀 Features

* 🎯 Accepts a user's learning goal through a chat interface
* 🤖 Uses Google Gemini to generate a personalized learning roadmap
* 🔍 Researches high-quality learning resources using SerpAPI
* 📄 Creates a Google Docs document containing the complete learning plan
* 📝 Updates the document with structured day-wise content
* 📅 Automatically schedules learning sessions in Google Calendar
* ⚡ Fully automated workflow built using n8n

---

## 🛠️ Tech Stack

* **n8n** – Workflow automation platform
* **Google Gemini 2.0 Flash** – AI model for planning and reasoning
* **SerpAPI** – Web search for learning resources
* **Google Docs API** – Document creation and updates
* **Google Calendar API** – Event scheduling

---

## 🏗️ Workflow Overview

```text
Chat Trigger
      │
      ▼
AI Agent (Google Gemini)
      │
      ├── Research Resources (SerpAPI)
      │
      ├── Create Google Document
      │
      ├── Update Document with Learning Plan
      │
      └── Create Google Calendar Events
```

---

## ⚙️ How It Works

1. The user enters a learning goal (for example, "Learn Full Stack Development in 60 days").
2. Google Gemini analyzes the request and generates a structured learning roadmap.
3. SerpAPI searches for relevant tutorials, documentation, and learning resources.
4. A Google Doc is created to store the complete learning plan.
5. The generated roadmap is written into the document.
6. Daily learning sessions are automatically scheduled in Google Calendar.

---

## 📂 Project Structure

```text
learning-path-generator/
│── workflow.json
│── README.md
│── screenshots/
│    ├── workflow.png
│    ├── google-doc.png
│    └── calendar.png
```

---

## 🚀 Getting Started

### Prerequisites

* n8n
* Google Account
* Google Docs API credentials
* Google Calendar API credentials
* SerpAPI API Key
* Google Gemini API Key

### Installation

1. Clone this repository.

```bash
git clone https://github.com/your-username/learning-path-generator.git
```

2. Open n8n.

3. Import the `workflow.json` file.

4. Configure all required API credentials.

5. Run the workflow.

---

## 📸 Screenshots

Add screenshots showing:

* Complete n8n workflow
* AI-generated Google Document
* Google Calendar events
* Chat interface (optional)

---

## 💡 Example

**Input**

```
Learn Python for AI in 30 days.
```

**Output**

* A 30-day learning roadmap
* Recommended courses and documentation
* Google Docs study plan
* Daily Google Calendar schedule

---

## 🔒 Security

* API keys and credentials are not included in this repository.
* Configure your own credentials inside n8n before running the workflow.

---

## 🔮 Future Enhancements

* Learning progress tracking
* Weekly progress reports
* Email reminders
* PDF roadmap export
* Support for multiple AI models
* Notion integration
* Personalized quizzes and assessments

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome. Feel free to fork this repository and submit a pull request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Rahul Gowda**

If you found this project helpful, consider giving it a ⭐ on GitHub.
