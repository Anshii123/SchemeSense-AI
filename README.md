# 🚀 AI Government Scheme Navigator

An **AI-powered intelligent welfare discovery platform** that helps citizens discover, filter, and apply for the most relevant **Central and State Government Schemes** based on their profile, eligibility, income, occupation, and location.

This project combines **rule-based eligibility logic**, **semantic search**, and **AI-driven recommendations** to bridge the gap between citizens and government welfare initiatives.

---

## 🌟 Problem Statement

Millions of citizens in India are unaware of the government schemes they are eligible for.

Even when schemes exist, people struggle with:

- Lack of awareness
- Complex eligibility rules
- Scattered information across portals
- Difficult application workflows
- Language and accessibility barriers

Our solution solves this problem using **AI-powered personalized scheme discovery**.

---

## 💡 Solution

The **AI Government Scheme Navigator** intelligently matches users with welfare schemes using:

- 📊 Structured eligibility filtering
- 🧠 Rule-based logic engine
- 🔍 Semantic search / RAG retrieval
- 🤖 AI recommendation system
- 📄 Application guidance workflow
- 📈 Ranking and scoring system

---

## ✨ Key Features

### 🎯 Smart Eligibility Matching
Checks eligibility based on:

- Age
- Income
- Occupation
- State
- Gender
- Caste category
- Land ownership
- Beneficiary type

---

### 🔍 AI-Based Scheme Search
Uses:

- Keyword-based search
- Semantic retrieval
- AI embeddings
- Context-aware matching

---

### 🤖 Personalized Recommendations
Ranks schemes using:

- Priority score
- Popularity score
- Relevance weight
- User profile similarity

---

### 📄 Application Guide
Provides:

- Required documents
- Application steps
- Official portal links
- Online / offline modes

---

### 📊 Structured Government Dataset
Contains **30 real-world schemes** with AI-compatible schema.

---

## 🏗️ Project Architecture

```text
User Input
   ↓
Profile Validation
   ↓
Eligibility Rule Engine
   ↓
AI Retrieval / RAG Layer
   ↓
Recommendation Engine
   ↓
Ranked Scheme Output
   ↓
Application Guidance
```

---

## 🧠 Dataset Schema

Each scheme follows a structured JSON schema:

```json
{
  "scheme_id": "SCH001",
  "scheme_name": "PM Kisan Samman Nidhi",
  "eligibility": {},
  "benefits": {},
  "application": {},
  "ai_fields": {},
  "scoring": {},
  "validity": {}
}
```

---

## 🛠️ Tech Stack

### Frontend
- React / Next.js
- Tailwind CSS
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB / JSON Dataset

### AI / ML
- Python
- RAG
- NLP
- Rule-based Recommendation System

---

## 📂 Project Structure

```bash
AI-Gov-Scheme-Navigator/
│
├── frontend/
├── backend/
├── dataset/
│   ├── schemes_master.json
│   └── user_profiles.json
│
├── models/
├── routes/
├── utils/
├── README.md
└── package.json
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/AI-Gov-Scheme-Navigator.git
cd AI-Gov-Scheme-Navigator
```

Install dependencies:

```bash
npm install
```

Run backend:

```bash
npm start
```

Run frontend:

```bash
npm run dev
```

---

## 📊 Sample Use Case

Input:

```json
{
  "age": 24,
  "income": 150000,
  "occupation": "student",
  "state": "Uttar Pradesh"
}
```

Output:

```text
Eligible Schemes:
- National Scholarship Scheme
- Free Laptop Scheme
- Skill India Mission
```

---

## 🎯 Future Scope

- Voice-enabled regional language support
- AI chatbot assistant
- Multilingual recommendations
- PDF form auto-fill
- Real-time government API integration

---

## 🏆 Impact

This platform can help:

- Students
- Farmers
- Women
- Workers
- Senior citizens
- Entrepreneurs

discover government schemes with **high accuracy and accessibility**.

---

## 👩‍💻 Contributors

- **Anshika Garg**
- Team Members

---

## ⭐ Support

If you found this project useful, consider giving it a **star ⭐** on GitHub.