# Project Requirements Document: Minimalist Tech Blog with AI Assistant

## 1. Project Overview
This project aims to build a personal technical blog with a minimalist tech style (low saturation, clean lines, light interactions) for a frontend engineer (9 years experience, specializing in Vue3/TS). The blog serves as a portfolio to showcase engineering capabilities and AI application practices.

## 2. Target Audience
- Recruiters and Interviewers: Looking for engineering skills, project experience, and technical depth.
- Technical Peers: Reading articles and learning from shared knowledge.

## 3. Core Features

### 3.1 Home Page
- **Personal Profile**: Introduction, years of experience, key skills (tags).
- **Latest Articles**: List of recent technical articles with titles, dates, and descriptions.
- **Navigation**: Simple header and footer.
- **AI Assistant Entry**: Floating icon for the AI assistant.

### 3.2 Article Detail Page
- **Markdown Rendering**: Render article content written in Markdown.
- **Code Highlighting**: Syntax highlighting for code blocks.
- **Copy Code**: Button to copy code snippets.
- **Article Meta**: Title, date, category.

### 3.3 AI Assistant (Chatbot)
- **Floating Widget**: Collapsible chat window in the bottom right corner.
- **Streaming Response**: SSE (Server-Sent Events) for typewriter effect.
- **Context Management**: Maintain conversation history.
- **Pre-defined Persona**: Specifically answers questions about the author's background, skills, and projects.
- **Integration**: Connect to LLM API (e.g., Doubao, Qwen).

## 4. Design Requirements
- **Style**: Minimalist Tech (Low Saturation).
- **Colors**:
  - Primary: #165DFF (Tech Blue)
  - Secondary: #36CFC9 (Cyan)
  - Background: #F5F7FA (Light Gray), #1D2129 (Dark Mode ready)
  - Text: #1D2129 (Primary), #4E5969 (Secondary)
- **Typography**: Inter or Source Han Sans.
- **Responsiveness**: Mobile-first adaptation.

## 5. Technical Constraints
- **Frontend**: Vue 3 + TypeScript + Vite.
- **State Management**: Pinia.
- **Routing**: Vue Router.
- **Styling**: SCSS / CSS.
- **Markdown**: `marked` library.
- **Highlighting**: `highlight.js`.
- **Icons**: SVG / Lucide.
