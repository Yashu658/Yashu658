# 👋 Hi, I'm Yashu Sharma   

🚀 **Backend & Full-Stack Developer** | Building scalable web applications, AI-powered platforms & multi-tenant SaaS solutions

“I architect robust backends and build production-ready applications — from AI-driven travel platforms to multi-tenant B2B SaaS ecosystems.”

---

## 👨‍💻 About Me

- 🔭 Currently building **AI-powered platforms** and **multi-tenant SaaS applications** at **SGV Soft Tech**
- 🌱 Deepening expertise in **TypeScript, AI Integration, and Scalable Backend Architecture**
- 💡 Passionate about **GenAI applications, marketplace platforms, and complex third-party integrations**
- 🎯 Goal: **Full-Stack / Backend Engineer → Senior track**
- 📫 Reach me on [LinkedIn](https://www.linkedin.com/in/yashu-sharma-16056b341/)

---

## 💼 Experience

**Backend Developer — SGV Soft Tech** *(Last 5 months)*
- Built and shipped backend systems and EJS admin panels for **4 production platforms**: Aaina (TravelTech), NiceIQ (MarTech SaaS), Tradava (Home Services Marketplace), and LockedBox (PropTech)
- Stack: **Node.js, Express.js, TypeScript, JavaScript, MongoDB, EJS** — with occasional frontend work in **React & Next.js**
- Delivered REST APIs consumed by **Next.js web apps, React apps, and Flutter mobile apps**
- Integrated **OpenAI, Stripe, Postmark, and Ayrshare** APIs across projects — and worked alongside a senior developer on Square POS integration
- Worked alongside senior developer **Nitesh Gurjar** on the NiceIQ platform

---

## 🛠 Tech Stack

### Backend & Runtime
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

### Database & ODM
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=for-the-badge&logo=mongoose&logoColor=white)

### Frontend & Templates
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![EJS](https://img.shields.io/badge/EJS-B4CA65?style=for-the-badge&logo=ejs&logoColor=black)

### AI & Integrations
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-008CDD?style=for-the-badge&logo=stripe&logoColor=white)
![Square](https://img.shields.io/badge/Square-3E4348?style=for-the-badge&logo=square&logoColor=white)

### Tools & DevOps
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

---

## 🚀 Featured Production Projects

> *Note: All four projects below were built at SGV Soft Tech. Source code is hosted on the company's private GitHub organization and cannot be shared publicly — architecture walkthroughs available on request.*

---

### 🧳 Aaina — AI-Powered Social Travel & Itinerary Platform
**Live:** [aaina.uk](https://aaina.uk/) | [Google Play](https://play.google.com/store/apps/details?id=com.aaina.travel&hl=en_IN) | [App Store](https://apps.apple.com/in/app/aaina-travel/id6782538878)

> A social travel app that transforms user-saved travel reels into optimized, day-by-day AI-generated itineraries.

**Tech Stack:** Node.js, Express, TypeScript, MongoDB, OpenAI API, EJS
**My Role:** Built the **entire backend REST API and EJS admin panel**. Flutter mobile apps (iOS/Android) were built by a separate Flutter developer against my APIs.

**Key Contributions:**
- 🏗️ Architected a **type-safe RESTful backend** with strongly typed controllers, services, and middleware
- 🗄️ Designed **referential MongoDB schemas** linking user profiles, metadata-rich travel reels (location, cost, duration), saved "Wanderlist" collections, and multi-day trip documents
- 🤖 Engineered a **structured-output OpenAI pipeline** that aggregates selected reel metadata + current trip parameters (destination, date range, day count) into a constrained prompt, generating chronological day-by-day itineraries
- 🧠 **Prompt engineering for realistic scheduling** — the system prompt is tuned to calculate transit/travel time between consecutive stops, use reel data (location, duration, cost) alongside current trip data, and sequence stops logically across days (Stop 1 → Stop 2 → Stop 3 with time slots)
- 🛠️ Built a **server-side EJS admin dashboard** for content moderation, location verification, and trip oversight

---

### 💼 NiceIQ (The Nice Corp) — Multi-Store CRM, POS Analytics & Marketing SaaS
**Live:** [thenicecorp.com](https://thenicecorp.com/) | [Admin Panel](https://admin.thenicecorp.com)

> A US-focused multi-tenant B2B SaaS platform enabling multi-business owners to centralize customer data, sync POS transactions, capture leads, and automate marketing.

**Tech Stack:** MERN Stack, EJS, Stripe API, Square POS API, Ayrshare API
**My Role:** Backend & admin panel developer, working alongside senior developer **Nitesh Gurjar** — owned several feature modules end-to-end.

**Key Contributions:**
- 📣 **Social Connect module (end-to-end)** — built the full module where users compose a post, choose target platforms, and publish directly through the integrated **Ayrshare API**
- 💳 **Stripe POS integration** — integrated Stripe billing for POS/subscription flows *(Square POS connection was handled by senior developer Nitesh Gurjar)*
- 🖥️ **Landing Page Builder module** — built a builder-style module allowing each user to create, customize, and publish their own live landing page
- 📱 **QR-to-Landing Page lead funnel** with dynamic QR generation and CRM lead tracking
- 📊 **CSV import/export** for customer and transaction data
- 🐛 Resolved **bug fixes** across backend and UI, and worked on **React UI + EJS admin UI** fixes
- 🛠️ Contributed to the **EJS super-admin portal** for tenant, subscription, and platform management

---

### 🔧 Tradava — Two-Sided Tradesperson Marketplace & Community Platform
**Status:** 🚧 In testing — live link coming soon *(UK-based)*

> A unified backend powering web, mobile, and admin clients for a home services marketplace with public job bidding, private invites, and a moderated community.

**Tech Stack:** Node.js, Express, MongoDB, EJS, Next.js API, Mobile API
**My Role:** Built the **Express backend, REST APIs, and EJS admin panel**. The Next.js web frontend and Flutter mobile apps were built by other team members against my APIs.

**Key Contributions:**
- 🌐 Designed a **unified multi-client REST API** serving Next.js web, Flutter mobile apps, and EJS admin panel with role-based access control
- 📋 Engineered a **dual-mode job lifecycle**:
  - **Public Jobs:** Multi-bid job postings with category-filtered feeds and in-app negotiation chat
  - **Private Jobs:** Access-controlled exclusive invites restricted to a single targeted tradesperson
- 💬 Built **contextual in-app messaging** linked to specific job listings for scope/pricing negotiations
- ⭐ Implemented **two-way review systems** with provider replies, complaint filing, and user blocking
- 👥 Developed a **moderated tradesperson community forum** with posts, likes, nested comments, and violation reporting
- 🛡️ Built comprehensive **trust & safety workflows** managed via EJS super-admin dashboard

---

### 📦 LockedBox Inc. — Automated Host Demand & Email Scheduling Engine
**Live:** [lockedbox.ca](https://lockedbox.ca/) *(web-only platform — no mobile app)*

> A Canadian peer-to-peer storage and parking marketplace with automated host demand notifications.

**Tech Stack:** Node.js, Express, MongoDB, Cron Jobs, Postmark API
**My Role:** Backend feature developer on the existing MERN codebase — owned the automated host demand email module.

**Key Contributions:**
- ⏰ Built **precision monthly Cron jobs** (`0 0 1,5,12 * *`) triggering host demand workflows on the 1st, 5th, and 12th of each month
- 📧 Integrated **Postmark API** with dynamic template mapping, decoupling email design from backend logic
- 🗄️ Wrote targeted **MongoDB queries** to fetch eligible hosts and aggregate storage/parking demand metrics
- ✅ Implemented **reliable delivery & error handling** for batch email dispatches across scheduled runs

---

## 📂 Early Projects (Learning & Internship)

*These are personal/learning projects from before my production work at SGV Soft Tech.*

- 🛒 [LuckyFoot – E-Commerce Platform](https://github.com/Yashu658/lucky-foot-ecommerce)  
  *Full-stack MERN footwear e-commerce site with authentication, cart, orders, and admin panel.*

- 💬 [ChatApp](https://github.com/Yashu658/ChatApp)  
  *Real-time chat app built with MERN + Socket.IO.*

- 🥗 [Fruitables React + Tailwind](https://github.com/Yashu658/Fruitables-React-Tailwind)  
  *Responsive React frontend styled with Tailwind CSS.*

- 🧑‍💼 [HR Portal](https://github.com/Yashu658/HR-Portal)  
  *Employee management portal with leave requests, profiles, and admin features.*

- 🌐 [Portfolio](https://github.com/Yashu658/portfolio)  
  *Personal portfolio site.*

✨ Explore more on my [GitHub Repositories](https://github.com/Yashu658?tab=repositories)

---

> ### 📌 A Note on My GitHub Activity
> *Day-to-day contributions live on **SGV Soft Tech's private GitHub organization**. The public repos **listed above** are personal/learning projects from before my production work — the four featured platforms above are company-owned and cannot be shared publicly.*

---

## 📊 GitHub Stats

![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=Yashu658&layout=compact&theme=radical)

![GitHub Streak](https://streak-stats.demolab.com?user=Yashu658&theme=radical)

---

## 🤝 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yashu-sharma-16056b341/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Yashu658)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yashus658@gmail.com)

---

⭐ **Open to opportunities in Backend Engineering, Full-Stack Development, and AI Integration roles!**
