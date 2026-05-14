# Cubie

> ⚠️ **Proprietary Notice & Portfolio Demonstration**
> 
> This repository is made public **strictly for portfolio viewing and technical evaluation purposes** by prospective employers and clients. 
> 
> **The code provided herein is Proprietary and All Rights are Reserved.** 
> You are welcome to review the architecture, read the code, and evaluate the engineering practices. However, downloading, copying, modifying, distributing, or using any part of this codebase for personal, educational, or commercial purposes is strictly prohibited without explicit written permission.

---

## 📖 Project Overview (專案總覽)

**Cubie** 是一個為教師、家長與學生打造的跨角色智慧教育平台。旨在透過數位化工具與生成式 AI 技術，降低教師備課負擔，並提供學生客製化的學習體驗。

*   **Team Size:** 7 人跨職能團隊 (4 Full-Stack Developers, 3 UI/UX Designers)
*   **Development Cycle:** 12 週 (Agile Development)
*   **My Role:** Full-Stack Developer (負責 AI 核心模組架構與權限系統設計)

---

## 🛠️ My Core Contributions (核心工程貢獻)

在本專案的 12 週開發週期內，我主要負責兩大核心系統的全端架構設計與開發：**生成式 AI 測驗引擎** 與 **RBAC 跨角色公告系統**。

### 1. Generative AI Assessment Engine (AI 智慧測驗模組)
傳統題庫系統缺乏彈性，我導入了 Google Gemini API，架構了一個能根據使用者 Context (學齡、程度) 動態生成內容的測驗引擎。

*   **Prompt Engineering & Context Injection:** 設計結構化的 Prompt，動態注入學生的年級與學習目標，引導 Gemini AI 產出符合學齡難度的題目與選項。
*   **Structured Data Parsing:** 確保 AI 回傳的非結構化文本能穩定轉換為 JSON 格式，提取出「題目、選項、正確解答、解題思路 (Reasoning)」，供前端精確渲染。
*   **State Management & Scoring System:** 在前端實作穩定的狀態管理，處理隨機題目的發派、使用者答題邏輯、即時防呆驗證，以及最終的自動計分與結果分析呈現。

### 2. Role-Based Announcement System (基於角色的公告系統)
為了滿足三方使用者的資訊同步需求，我設計並實作了具備資料庫持久化與權限控管的公告發布系統。

*   **RBAC (Role-Based Access Control) 權限路由:** 於前後端實作嚴格的權限檢驗。
    *   **Teacher (教師):** 具備完整 CRUD (建立、讀取、更新、刪除) 權限，可於專屬 Dashboard 管理公告狀態。
    *   **Parent & Student (家長與學生):** 僅具備 Read-only (唯讀) 權限，確保資料流向的安全性與單一性。
*   **RESTful API & Database Integration:** 設計並實作後端 API 端點，將公告數據 (標題、內容、時間戳記、發布者資訊) 安全地寫入並儲存於 MongoDB。
*   **Data Flow Optimization:** 確保前端能在不同角色登入時，精準 Fetch 對應權限的資料，並呈現正確的 UI 互動元件 (例如僅教師能看到「編輯」按鈕)。

---

## 💻 Tech Stack (技術堆疊)

*   **Frontend:** React.js, Next.js, Tailwind CSS
*   **Backend:** Node.js, Express.js
*   **AI & 3rd Party APIs:** Google Gemini API
*   **Database:** MongoDB
*   **Version Control & Deployment:** Git, GitHub

---

## 🚀 Key Engineering Takeaways (專案工程挑戰與收穫)

1.  **AI 落地的不可控性處理：** 學習到在串接 LLM (大語言模型) 時，不能完全信任 API 的回傳格式。我透過實作防呆機制與格式化解析，確保了 AI 產生的題目不會導致前端畫面崩潰 (Crash)。
2.  **複雜系統的狀態同步：** 在跨角色的公告系統中，深刻體會到資料庫 Schema 設計與 API 權限驗證 (Authorization) 對於系統資訊安全的重要性。
---

##Old README
#Folder Structure

CUBIE/
│
├── client/ # React frontend application
│ ├── public/ # Static files such as favicon, robots.txt, etc.
│ ├── src/ # Main source code directory
│ │ ├── assets/ # Assets like images, fonts, and styles
│ │ ├── components/ # Reusable UI components (e.g., buttons, cards)
│ │ ├── context/ # Global state management using React Context API (e.g., UserContext)
│ │ ├── hooks/ # Custom React hooks (e.g., useAuth)
│ │ ├── pages/ # Page-level components (e.g., Home.jsx, Login.jsx)
│ │ ├── routes/ # React Router configuration
│ │ ├── services/ # API requests and external service handlers
│ │ ├── App.css # Global app styles
│ │ ├── App.jsx # Main component defining routing and shared layout
│ │ ├── index.css # Base CSS settings (reset styles and utility classes)
│ │ └── main.jsx # Entry point for Vite; renders App.jsx via ReactDOM
│ ├── .env # Environment variables for frontend (must start with VITE\_)
│ ├── eslint.config.js # ESLint configuration file for code quality
│ ├── index.html # HTML file for mounting the React app (used by Vite)
│ ├── package.json # Defines frontend dependencies and scripts
│ ├── README.md # Documentation for the frontend
│ └── vite.config.js # Configuration file for Vite (build and dev server settings)
│
├── server/ # Node.js + Express backend application
│ ├── config/ # Environment and database configuration (e.g., mongoose.connect)
│ ├── controllers/ # Logic for handling specific API routes (e.g., UserController.js)
│ ├── middlewares/ # Common request preprocessing (e.g., auth, validation, error handling)
│ ├── models/ # Database schemas and models (e.g., User.js, Event.js)
│ ├── routes/ # API endpoint definitions and routing (e.g., /api/users)
│ ├── services/ # Business logic and external service integrations
│ ├── utils/ # Reusable utility functions (e.g., token generation, formatting)
│ ├── .env # Environment variables for backend (e.g., DB URI, JWT secret)
│ ├── app.js # Express app setup (routing and middleware configuration)
│ ├── package.json # Defines backend dependencies and scripts
│ └── server.js # Entry point for starting the Express server (loads app.js and listens)
│
├── chat-server/ # Backend for real-time chat functionality
│ ├── config/ # Database connections and environment settings
│ ├── controllers/ # Logic for processing API requests
│ ├── middlewares/ # Common pre-processing like authentication
│ ├── models/ # Database schema definitions
│ ├── routes/ # API endpoints and routing
│ ├── services/ # Core real-time communication logic, including Socket.IO
│ ├── utils/ # Reusable helper functions
│ ├── .env # Environment variables file
│ ├── app.js # Express app basic setup
│ ├── package.json # Dependencies and scripts
│ └── server.js # Server entry point
│
├── package-lock.json #　 ensures consistent, locked dependency versions across your entire monorepo.
├── package.json # Shared dependencies for monorepo setup (used by both client and server)
├── README.md # Overview and setup instructions for the entire project
└── .gitignore # Files and folders to be ignored by Git (e.g., node_modules, .env)
