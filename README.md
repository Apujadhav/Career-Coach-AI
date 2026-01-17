# 🚀 Career Coach AI – Smart Career Guidance System

**AI-Powered Full-Stack Career Coach | Portfolio & Placement Project**

Career Coach AI is a **full-stack, AI-driven career guidance platform** that helps users make informed career decisions through personalized insights, AI-generated resumes, cover letters, and interview preparation.

---

## 📖 Project Overview

This project simulates a real-world **intelligent career coaching platform** that assists users throughout their professional journey.

The system provides:
- Secure user authentication and onboarding
- Personalized AI-powered career guidance
- Resume and cover letter generation
- Interview preparation support
- Clean and responsive user experience

The application is built using **modern full-stack technologies** with scalable and secure architecture.

---

## 🧠 Problem Statement

Traditional career guidance systems are often generic, static, and non-personalized.  
Career Coach AI addresses this gap by leveraging **Generative AI** to deliver **real-time, personalized career coaching** within a unified platform.

---

## 🎯 Key Features

- 🔐 Secure authentication using **Clerk**
- 🤖 AI-powered career insights
- 📝 AI-generated resumes
- ✉️ Personalized cover letter generation
- 🎤 Interview preparation and guidance
- 📊 Career and industry insights
- ⚡ Fast and responsive UI

---

## 🛠️ Implementation Highlights

- **Frontend:** Next.js with modern routing and component-based UI  
- **Backend:** Server actions and API routes within Next.js  
- **Database:** Prisma ORM with SQL database  
- **Authentication:** Clerk authentication and protected routes  
- **AI Integration:** Gemini API for generative AI features  
- **Configuration:** Secure environment-based setup  

---

## 🔐 Environment Configuration

Create a `.env` file in the root directory of the project and add the following variables:

```env
DATABASE_URL=

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/onboarding
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboarding

GEMINI_API_KEY=
⚠️ Important Notes

Do NOT commit the .env file to version control

Restart the development server after updating environment variables

⚙️ Setup & Run Instructions
🔹 Prerequisites
Node.js (v18 or higher)

npm

Git

🔹 Local Setup
bash
Copy code
git clone https://github.com/Apujadhav/Career-Coach-AI.git
cd Career-Coach-AI
npm install
npm run dev
The application runs at:

arduino
Copy code
http://localhost:3000
🔌 Application Modules
User authentication and onboarding

AI-powered career guidance

Resume and cover letter generation

Interview preparation workflows

Protected routes for authenticated users

📂 Project Structure
ruby
Copy code
Career-Coach-AI/
├── app/                    # Next.js application logic
├── components/             # Reusable UI components
├── hooks/                  # Custom React hooks
├── lib/                    # Utilities and helpers
├── prisma/                 # Database schema & migrations
├── public/                 # Static assets
├── .env                    # Environment variables
├── next.config.mjs
├── package.json
├── README.md
└── ...
🚀 Deployment
Deployment planned / completed on Vercel

Environment variables configured via hosting dashboard

Scalable serverless architecture

👤 Author
Apurva Jadhav
Final Year Computer Engineering Student
