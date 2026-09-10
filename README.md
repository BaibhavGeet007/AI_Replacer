# 🛡️ Tourist Safety AI Chatbot

### AI-Powered Tourist Assistance, Safety Monitoring & Digital Identity

An intelligent tourism safety platform designed to provide **real-time AI assistance, digital identity management, and centralized safety information** for travelers.

The platform combines an AI-powered conversational interface with user profiles, safety monitoring, and a backend infrastructure designed to support secure digital identities for tourists.

---

## 🌐 Overview

Traveling in an unfamiliar location can involve a number of challenges — from finding reliable information to responding to unexpected safety situations.

The **Tourist Safety AI Chatbot** provides a unified digital platform where tourists can interact with an AI assistant, manage their digital profile, and access safety-related functionality from a single interface.

The system is built around three core principles:

> **Assist. Identify. Protect.**

### Assist

Provide tourists with an intelligent conversational assistant capable of answering travel-related questions and providing contextual guidance.

### Identify

Maintain a digital tourist profile that can serve as the foundation for a secure digital identity.

### Protect

Provide safety-focused functionality through a dedicated safety dashboard and backend services.

---

# 🎯 Problem Statement

Tourists frequently face challenges such as:

* Lack of reliable local information
* Difficulty communicating in unfamiliar environments
* Uncertainty during emergencies
* Limited access to centralized safety resources
* Difficulty sharing essential identity information when required
* Fragmented tourism and safety services

Traditional travel applications primarily focus on **destinations, hotels, transportation, and recommendations**.

They often do not provide a unified layer connecting:

**Tourist Assistance + Digital Identity + Safety Infrastructure**

This project explores how AI and secure digital identity technologies can be combined to address that gap.

---

# 💡 Our Solution

The Tourist Safety AI Chatbot provides a centralized platform where tourists can interact with an AI assistant while maintaining a digital profile and accessing safety-oriented functionality.

```text
                    TOURIST
                       │
                       ▼
             ┌──────────────────┐
             │   Web Interface  │
             └────────┬─────────┘
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
     AI Assistant   Profile    Safety
       Chat         System     Dashboard
          │           │           │
          └───────────┼───────────┘
                      ▼
             ┌──────────────────┐
             │     Convex       │
             │ Backend Services │
             └────────┬─────────┘
                      │
             ┌────────┴─────────┐
             ▼                  ▼
        Authentication      Application Data
```

---

# ✨ Key Features

## 🤖 AI Tourist Assistant

The platform includes a conversational AI interface designed to act as a digital travel assistant.

Potential use cases include:

* Travel-related questions
* Local information
* Tourist guidance
* General safety guidance
* Destination assistance
* Context-aware conversations

The chatbot interface is implemented in:

```text
src/components/ChatInterface.tsx
```

---

## 🛡️ Safety Dashboard

The application includes a dedicated safety interface for presenting tourist safety functionality.

Located at:

```text
src/components/SafetyDashboard.tsx
```

The safety layer provides the foundation for future functionality such as:

* Emergency assistance
* Safety alerts
* Important local contacts
* Incident reporting
* Location-based safety information
* Emergency response workflows

---

## 🪪 Digital Tourist Identity

The platform incorporates the concept of **digital identities for tourists**, providing a foundation for securely representing a tourist's profile.

The identity layer can be extended to support:

* Digital tourist IDs
* Verified identity information
* Emergency identification
* Controlled information sharing
* Identity verification
* Blockchain-backed identity records

> **Note:** The current implementation provides the application architecture and profile infrastructure; blockchain-based identity verification can be expanded as part of the production roadmap.

---

## 👤 Tourist Profile

Users can create and manage their profile through:

```text
src/components/ProfileSetup.tsx
```

The profile system provides a foundation for maintaining relevant tourist information and connecting it with the application's safety and assistance features.

---

## 🔐 Authentication

Authentication is handled through **Convex Auth**.

The project currently uses an authentication configuration intended to simplify development and onboarding.

Authentication-related functionality is located within:

```text
convex/auth.ts
convex/auth.config.ts
```

For production deployment, authentication should be configured according to the application's security and identity requirements.

---

# 🧠 AI Architecture

The application integrates the **OpenAI SDK** to provide AI-powered functionality.

The high-level interaction flow is:

```text
User
 │
 ▼
Chat Interface
 │
 ▼
Application Backend
 │
 ▼
AI Service
 │
 ▼
AI Response
 │
 ▼
Tourist
```

This architecture can later be expanded with:

* Retrieval-Augmented Generation (RAG)
* Destination knowledge bases
* Government tourism information
* Emergency information
* Multilingual assistance
* Location-aware responses
* Personalized travel recommendations

---

# ⚙️ Backend Architecture

The backend is implemented using **Convex**.

Relevant backend modules include:

```text
convex/
├── _generated/
├── auth.config.ts
├── auth.ts
├── chat.ts
├── http.ts
├── profile.ts
├── router.ts
├── safety.ts
├── schema.ts
└── seedData.ts
```

### Backend Responsibilities

The Convex backend provides infrastructure for:

* Authentication
* User profiles
* Chat functionality
* Safety functionality
* Database schema
* HTTP routes
* Application data
* Seed data

---

# 🏗️ Technology Stack

| Technology       | Role                              |
| ---------------- | --------------------------------- |
| **React 19**     | Frontend UI                       |
| **TypeScript**   | Type-safe application development |
| **Vite 6**       | Frontend build tooling            |
| **Convex**       | Backend & reactive database       |
| **Convex Auth**  | Authentication                    |
| **OpenAI SDK**   | AI functionality                  |
| **Tailwind CSS** | UI styling                        |
| **PostCSS**      | CSS processing                    |
| **Sonner**       | Notifications/toasts              |
| **ESLint**       | Code quality                      |
| **Prettier**     | Code formatting                   |

---

# 📁 Project Structure

```text
tourist-safety-ai/
│
├── convex/
│   ├── _generated/
│   │
│   ├── auth.config.ts
│   ├── auth.ts
│   ├── chat.ts
│   ├── http.ts
│   ├── profile.ts
│   ├── router.ts
│   ├── safety.ts
│   ├── schema.ts
│   └── seedData.ts
│
├── src/
│   ├── components/
│   │   ├── ChatInterface.tsx
│   │   ├── ProfileSetup.tsx
│   │   └── SafetyDashboard.tsx
│   │
│   ├── lib/
│   │   └── utils.ts
│   │
│   ├── App.tsx
│   ├── SignInForm.tsx
│   ├── SignOutButton.tsx
│   ├── index.css
│   └── main.tsx
│
├── components.json
├── eslint.config.js
├── index.html
├── package.json
├── postcss.config.cjs
├── tailwind.config.js
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
├── vite.config.ts
└── README.md
```

---

# 🚀 Getting Started

## Prerequisites

Make sure the following are installed:

* **Node.js**
* **npm**
* A modern web browser
* A Convex development environment/account

Verify Node.js and npm:

```bash
node --version
npm --version
```

---

## 1. Clone the Repository

```bash
git clone <repository-url>
```

Navigate to the project directory:

```bash
cd tourist-safety-ai
```

---

## 2. Install Dependencies

```bash
npm install
```

---

## 3. Configure Environment Variables

Create or configure the required environment variables in:

```text
.env.local
```

Do **not** commit secrets, API keys, authentication credentials, or private deployment information to Git.

A typical environment configuration may include the required Convex and AI service credentials.

---

## 4. Start the Development Environment

The project is configured to start both the frontend and backend using:

```bash
npm run dev
```

This runs:

```text
Frontend → Vite
Backend  → Convex
```

The frontend will normally be available on the local Vite development URL shown in your terminal.

---

# 🏗️ Production Build

Create an optimized frontend build:

```bash
npm run build
```

The generated production assets will be placed in:

```text
dist/
```

---

# 🧪 Type Checking & Validation

The project includes a combined validation workflow:

```bash
npm run lint
```

This performs TypeScript checks for both the application and Convex backend and validates the production build.

---

# 📦 Available Commands

| Command                | Description                            |
| ---------------------- | -------------------------------------- |
| `npm install`          | Install dependencies                   |
| `npm run dev`          | Start frontend and Convex backend      |
| `npm run dev:frontend` | Start Vite frontend                    |
| `npm run dev:backend`  | Start Convex backend                   |
| `npm run build`        | Build the frontend                     |
| `npm run lint`         | Type-check, validate Convex, and build |
| `npm run astro`        | Reserved CLI script                    |

---

# 🔒 Security Considerations

Because this platform deals with tourist profiles and potentially sensitive safety information, security should be treated as a core architectural requirement.

Production deployments should consider:

* Secure authentication
* Role-based authorization
* Encrypted communication
* Minimal collection of personal information
* Secure API key management
* Input validation
* Rate limiting
* Audit logging
* Controlled data sharing
* Secure emergency workflows

### API Keys

Never expose private API keys in frontend code.

Environment variables should be used for sensitive credentials.

```text
.env.local
```

should remain excluded from version control.

---

# 🪪 Digital Identity & Blockchain Roadmap

The digital identity component is designed with future blockchain integration in mind.

A potential future architecture could look like:

```text
Tourist
   │
   ▼
Digital Identity
   │
   ├───────────────┐
   ▼               ▼
Verified Data   Emergency Data
   │               │
   └───────┬───────┘
           ▼
     Identity Layer
           │
           ▼
   Blockchain / DLT
           │
           ▼
   Verifiable Credentials
```

Potential applications include:

* Tamper-resistant identity records
* Verifiable tourist credentials
* Decentralized identity
* Selective disclosure
* Cross-agency identity verification
* Emergency identification

Blockchain should be introduced selectively where it provides a genuine trust, verification, or interoperability benefit.

---

# 🗺️ Future Roadmap

## Phase 1 — Core Platform

* [x] AI chatbot interface
* [x] Tourist profile system
* [x] Authentication
* [x] Safety dashboard
* [x] Convex backend
* [x] Structured application data

## Phase 2 — Smart Tourism

* [ ] GPS-based assistance
* [ ] Destination-aware responses
* [ ] Multilingual AI assistant
* [ ] Local attraction recommendations
* [ ] Personalized travel guidance

## Phase 3 — Safety Infrastructure

* [ ] SOS functionality
* [ ] Emergency contact integration
* [ ] Location sharing
* [ ] Safety alerts
* [ ] Incident reporting
* [ ] Nearby emergency services

## Phase 4 — Digital Identity

* [ ] Verified digital tourist ID
* [ ] Verifiable credentials
* [ ] Selective identity disclosure
* [ ] Blockchain/DLT integration
* [ ] Cross-platform identity verification

## Phase 5 — Intelligent Tourism Ecosystem

* [ ] Real-time location intelligence
* [ ] Risk-aware route recommendations
* [ ] AI-based anomaly detection
* [ ] Government tourism integration
* [ ] Emergency response coordination
* [ ] Analytics dashboard

---

# 🌍 Potential Impact

### 👨‍🦱 For Tourists

* Faster access to reliable assistance
* Centralized safety information
* Digital identity support
* Easier access to emergency resources

### 🏛️ For Authorities

* Better visibility into tourist safety
* Potential emergency coordination
* Structured tourist information
* Improved digital service delivery

### 🏨 For Tourism Stakeholders

* Better communication with visitors
* Digital service integration
* Potential safety and assistance APIs

### 🚑 For Emergency Services

A future integrated version could provide controlled access to essential information during emergencies, reducing the time required to identify and assist a tourist.

---

# 🔌 API & Backend Extensibility

User-defined HTTP routes are organized within:

```text
convex/router.ts
convex/http.ts
```

This structure allows the platform to expose backend functionality to future applications and external services.

Potential integrations include:

* Tourism portals
* Emergency services
* Government systems
* Travel applications
* Transportation providers
* Hospitality platforms

---

# 🧪 Development Guidelines

When contributing to the project:

1. Use TypeScript for application code.
2. Keep frontend components modular.
3. Keep Convex backend logic separated by responsibility.
4. Validate all user-provided input.
5. Never commit secrets or API keys.
6. Test authentication and authorization flows.
7. Run `npm run lint` before submitting changes.
8. Document major architectural changes.

---

# 🤝 Contributing

Contributions are welcome.

### Create a feature branch

```bash
git checkout -b feature/your-feature
```

### Install dependencies

```bash
npm install
```

### Run the development environment

```bash
npm run dev
```

### Validate the project

```bash
npm run lint
```

Submit a pull request with a clear explanation of:

* The problem being solved
* The proposed solution
* Implementation details
* Testing performed
* Expected impact

---

# 📄 License

This project is intended for educational, research, and hackathon development purposes.

Add an appropriate open-source license before public production distribution.

---

# 👥 Project

## 🛡️ Tourist Safety AI Chatbot

**AI-Powered Assistance • Digital Identity • Tourist Safety**

Built with:

**React · TypeScript · Vite · Convex · OpenAI · Tailwind CSS**

---

# 🚀 Vision

The long-term vision of this project is to create a **trusted digital safety layer for tourism** — connecting travelers with AI assistance, secure digital identity, location intelligence, and emergency support through one unified platform.

> **“Travel smarter. Stay safer. Explore with confidence.”**
