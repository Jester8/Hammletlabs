#  HammletLabs — AI-Powered Learning Platform

**HammletLabs** is an AI-driven education platform designed to create personalized learning experiences for students. Powered by **Claude AI**, HammletLabs generates custom-tailored courses for each learner based on their academic goals, performance, and interests.

The platform’s first major focus is integrating **WhatsApp AI tutoring** for Nigerian students preparing for **JAMB (Joint Admissions and Matriculation Board)** exams — particularly in **Mathematics**.

---

## 🚀 Tech Stack

| Layer                     | Technology                                         |
| :------------------------ | :------------------------------------------------- |
| **Frontend**              | [Next.js](https://nextjs.org/)                     |
| **Backend**               | [Node.js](https://nodejs.org/) + Express           |
| **Database**              | [MongoDB](https://www.mongodb.com/)                |
| **AI Integration**        | [Claude AI API](https://www.anthropic.com/product) |
| **Deployment**            | [Vercel](https://vercel.com/)                      |
| **Messaging Integration** | WhatsApp Cloud API / Twilio API                    |

---

## 🧩 Core Features

* 🎯 **AI-Personalized Courses** — Automatically generates study materials based on user progress and needs.
* 💬 **WhatsApp AI Tutor** — Students can chat with the AI directly on WhatsApp for learning assistance.
* 📊 **Performance Tracking** — AI monitors student progress and adjusts difficulty dynamically.
* 🧠 **Claude AI Integration** — Uses Anthropic’s Claude model for reasoning, explanation, and question generation.
* 🌍 **Focus Region:** Nigeria (targeting students preparing for JAMB exams).

---

## 🧰 Prerequisites

Before you begin, ensure you have the following installed:

* [Node.js (v18+)](https://nodejs.org/)
* [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
* [MongoDB Atlas](https://www.mongodb.com/atlas) or local MongoDB instance
* [Claude AI API Key](https://console.anthropic.com/)
* [WhatsApp Cloud API Access](https://developers.facebook.com/docs/whatsapp/cloud-api)

---

## 🏗️ Project Structure

```
HammletLabs/
│
├── backend/                  # Node.js + Express server
│   ├── src/
│   │   ├── controllers/      # API route logic
│   │   ├── models/           # MongoDB schemas
│   │   ├── routes/           # Express routes
│   │   └── utils/            # Helper functions
│   └── server.js             # Entry point for backend
│
├── frontend/                 # Next.js app
│   ├── pages/
│   ├── components/
│   ├── styles/
│   ├── utils/
│   └── package.json
│
├── .env                      # Environment variables
└── README.md
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/hammletlabs.git
cd hammletlabs
```

---

### 2️⃣ Environment Configuration

Create a `.env` file in the project root with the following variables:

```bash
# Backend
MONGO_URI=your_mongodb_connection_string
CLAUDE_API_KEY=your_claude_ai_api_key
WHATSAPP_API_TOKEN=your_whatsapp_api_token
PORT=5000

# Frontend
NEXT_PUBLIC_API_URL=http://localhost:5000
```

---

### 3️⃣ Install Dependencies

#### Backend Setup

```bash
cd backend
npm install
```

#### Frontend Setup

```bash
cd ../frontend
npm install
```

---

### 4️⃣ Run Development Servers

#### Start Backend Server

```bash
cd backend
npm run dev
```

#### Start Frontend (Next.js)

```bash
cd ../frontend
npm run dev
```

The app should now be running on **[http://localhost:3000](http://localhost:3000)**.

---

## 🔌 Claude AI Integration

The backend communicates with **Claude AI** through HTTP requests to generate:

* Personalized lesson plans
* Explanations for math problems
* Interactive quizzes for students


## 💬 WhatsApp Integration (Phase 1 Focus)

* Uses **Meta WhatsApp Cloud API** to connect with students.
* Students interact via WhatsApp messages; the AI responds using Claude-generated replies.
* Integration Flow:

  1. Student sends a message via WhatsApp.
  2. Node.js server receives webhook event.
  3. Message is processed and sent to Claude API.
  4. Claude’s response is returned to the student on WhatsApp.



---

## 📦 Deployment (Vercel + MongoDB Atlas)

### Deploy Frontend

1. Push your Next.js project to GitHub.
2. Connect the repo to [Vercel](https://vercel.com/).
3. Add environment variables from `.env`.
4. Deploy.

### Deploy Backend

Use [Render](https://render.com/), [Railway](https://railway.app/), or [Vercel Serverless Functions].

---

## 🧠 Future Roadmap

* ✅ WhatsApp AI Tutor (Math)
* 🔄 Expand to Physics, Chemistry, and English
* 📱 Mobile App Integration
* 🧾 AI Course Recommendation System
* 🌍 Multi-region Support (Ghana, Kenya, South Africa)




## 🪪 License

This project is licensed under the **MIT License**.
See the [LICENSE](LICENSE) file for more details.

---

## 💡 Acknowledgements

* [Next.js](https://nextjs.org/)
* [Anthropic Claude AI](https://www.anthropic.com/)
* [MongoDB](https://www.mongodb.com/)
* [Vercel](https://vercel.com/)
* [Meta WhatsApp Cloud API](https://developers.facebook.com/docs/whatsapp)
