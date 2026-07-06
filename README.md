# 🛍️ AI Shopping Assistant (Telegram + n8n + AI)

An AI-powered Shopping Assistant built with **n8n**, **Telegram**, and **Large Language Models (LLMs)** that helps users search for products using natural language. The assistant fetches real-time product information from Amazon and provides personalized recommendations directly inside Telegram.

---

# 📌 Project Overview

Online shopping often overwhelms users with hundreds of product options, making it difficult to compare prices, ratings, and features.

This project solves that problem by creating an intelligent shopping assistant that:

* 🔍 Understands natural language product queries
* 💬 Works directly inside Telegram
* 🤖 Uses AI to interpret user intent
* 🛒 Fetches live Amazon product data
* ⭐ Returns the top relevant products with ratings and prices
* 👕 Provides personalized shopping and fashion recommendations

Everything happens within Telegram, eliminating the need to browse multiple shopping websites.

---

# 🚀 Features

* 📱 Telegram Bot Integration
* 🤖 AI-powered Product Search
* 💬 Text-based Shopping Queries
* 🎤 Voice Message Support (Future Enhancement)
* 🛍️ Real-time Amazon Product Search
* ⭐ Product Ratings
* 💰 Live Pricing
* 👔 Personalized Fashion Recommendations
* ⚡ Instant Responses
* 🔄 Automated Workflow using n8n

---

# 🛠️ Tech Stack

### Workflow Automation

* n8n

### AI Model

* Google Gemini
* Claude (Optional)

### Messaging Platform

* Telegram Bot API

### Data Source

* Amazon India
* Scraper API

### Integration

* HTTP Request Node

---

# 🏗️ Workflow Architecture

```text
User (Telegram)
        │
        ▼
Telegram Trigger
        │
        ▼
AI Agent (Gemini / Claude)
        │
        ▼
Extract Product Query
        │
        ▼
HTTP Request
        │
        ▼
Scraper API
        │
        ▼
Amazon India
        │
        ▼
Product Results
        │
        ▼
AI Formats Response
        │
        ▼
Telegram Reply
```

---

# 📂 Project Structure

```text
ai-shopping-assistant/
│
├── README.md
├── workflow/
│   └── ai-shopping-assistant.json
├── screenshots/
├── docs/
└── LICENSE
```

---

# ⚙️ How It Works

## Step 1 – Configure Telegram Bot

* Open Telegram.
* Search for **BotFather**.
* Create a new bot using `/newbot`.
* Copy the Bot Token.
* Add the Telegram Trigger node in n8n.
* Connect your bot using the token.

---

## Step 2 – Add an AI Agent

Configure an AI model such as **Google Gemini** or **Claude**.

The AI agent:

* Understands user intent
* Extracts product requirements
* Generates structured search queries
* Formats responses

Example:

**User Input**

```
Red shoes under ₹2000
```

The AI extracts:

* Product: Red Shoes
* Budget: ₹2000

---

## Step 3 – Search Products

Use the **HTTP Request** node to call the **Scraper API**.

The API retrieves:

* Product Name
* Price
* Rating
* Product URL
* Image
* Availability

from **Amazon India** in real time.

---

## Step 4 – Send Response

The AI formats the retrieved products into a clean and readable message.

Example:

```
Top 5 Results

1. Puma Running Shoes
₹1,899
⭐ 4.5

2. Adidas Sneakers
₹1,999
⭐ 4.4

3. Campus Shoes
₹1,699
⭐ 4.3
```

The formatted response is sent back to the user through Telegram.

---

# 📷 Screenshots

Add screenshots inside the `screenshots` folder.

Example:

```markdown
![Telegram Bot](screenshots/telegram-bot.png)

![Workflow](screenshots/workflow.png)

![Response](screenshots/result.png)
```

---

# 💬 Example Queries

* Running shoes under ₹3000
* Red shirt under ₹2000
* Best smartwatch below ₹5000
* Wireless earbuds under ₹2500
* Formal shoes for men
* Black hoodie for women
* Gaming mouse under ₹1500

---

# 🌟 Future Enhancements

* 🎤 Voice Search
* 🖼️ Image-based Product Search
* ❤️ Wishlist Support
* 🛒 Cart Suggestions
* 💳 Price Drop Alerts
* 📈 Product Comparison
* 🧠 Personalized Shopping History
* 🏷️ Coupon Recommendations
* 🌐 Multi-store Search (Amazon, Flipkart, Myntra)

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a new branch.
3. Commit your changes.
4. Push your branch.
5. Open a Pull Request.

---

# 📄 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

**Rahul G Gowda**

GitHub: https://github.com/Rahulggowda

---

⭐ If you found this project useful, consider giving it a star on GitHub!
