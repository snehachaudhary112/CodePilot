# 🚀 CodePilot

CodePilot is an AI-powered code exploration and debugging assistant built with **Next.js** and **Firebase**.  
It helps developers work efficiently with **large codebases (thousands of lines of code)** by enabling **smart search**, **error discovery**, and **AI-based code understanding**.

Instead of manually searching through files, users can simply describe what they are looking for — and CodePilot finds it.

---

## 🧠 What Problem Does CodePilot Solve?

When working on large projects:
- Developers forget function names
- Errors are hard to locate
- Code becomes difficult to understand over time

**CodePilot solves this by allowing users to search code using related words, logic, or intent — not just exact matches — and by providing AI explanations and debugging help.**

---

## ✨ Key Features

### 🔍 Smart Code Search
- Search code using **similar words or logic**
- Find functions even without knowing exact names
- Works efficiently with thousands of lines of code

### 🐞 Error Discovery & Debugging
- Locate error-related code quickly
- Identify problematic logic
- Reduce manual file scanning

### 🤖 AI Code Helper
- Explain what a function does
- Describe complex or legacy code
- Help debug and understand errors
- Answer natural language questions about code

### 📄 Code Description & Understanding
- Convert code into **human-readable explanations**
- Step-by-step logic breakdown
- Perfect for onboarding new developers

### 🔐 Secure Authentication
- Firebase Authentication
- User-based access control
- Secure environment configuration

### ⚡ Performance & Scalability
- Built with Next.js (TypeScript)
- Fast routing and rendering
- Scalable Firebase backend

---

## 🧭 How Users Use CodePilot

### 1️⃣ Open the Application
- Access via browser (local or deployed)
- Log in using secure authentication

### 2️⃣ Work With Large Codebases
- Open or upload projects containing thousands of lines of code

### 3️⃣ Search Using Intent (Main Feature)
Users can type:
- Similar function names  
- Related logic or behavior  
- Natural language descriptions  

**Example searches:**
- *“Function that validates user input”*
- *“API error handling logic”*
- *“Auth middleware check”*

CodePilot finds the most relevant code sections.

---

### 4️⃣ Find Errors Faster
- Search error-related keywords
- Navigate directly to problematic code
- Understand root causes using AI explanations

---

### 5️⃣ Use the AI Helper 🤖
Users can ask:
- *“What does this function do?”*
- *“Why might this code fail?”*
- *“Explain this logic in simple terms”*

The AI provides:
- Clear explanations
- Debugging suggestions
- Code understanding support

---

### 6️⃣ Improve Productivity
- Spend less time searching
- Understand code faster
- Debug efficiently
- Work confidently on large projects

---

## 🎯 Who Is This For?

- Developers working with **large or legacy codebases**
- Teams maintaining complex applications
- Beginners learning unfamiliar projects
- Professionals who want faster debugging and navigation

---

## 🛠️ Tech Stack

- **Frontend:** Next.js (TypeScript)
- **Backend / BaaS:** Firebase
- **Styling:** Tailwind CSS
- **Authentication:** Firebase Auth
- **Database:** Firestore
- **Linting:** ESLint
- **Package Manager:** npm

---

## 📂 Project Structure

```bash
codepilot/
├── src/                 # Application source code
├── styles/              # Global styles
├── .env                 # Environment variables
├── .firebaserc          # Firebase project config
├── firebase.json        # Firebase hosting config
├── next.config.ts       # Next.js configuration
├── tailwind.config.ts   # Tailwind configuration
├── tsconfig.json        # TypeScript config
├── package.json         # Dependencies & scripts
└── README.md            # Documentation

⚙️ Environment Variables

Create a .env file in the root directory:

NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_auth_domain
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_storage_bucket
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id


❗ Never commit .env files to version control.

🚀 Getting Started (Local Setup)
npm install
npm run dev


Open: http://localhost:3000

🔥 Firebase Setup & Deployment
npm install -g firebase-tools
firebase login
firebase deploy

📜 Available Scripts
Command	Description
npm run dev	Start development server
npm run build	Build for production
npm run start	Run production build
npm run lint	Run ESLint