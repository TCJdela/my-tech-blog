# Technical Architecture Document

## 1. Overview
The project is a Single Page Application (SPA) built using Vue 3 and TypeScript, bundled with Vite. It features a minimalist design, client-side Markdown rendering, and an integrated AI assistant powered by external LLM APIs.

## 2. Tech Stack
- **Framework**: Vue 3 (Composition API, Script Setup)
- **Language**: TypeScript
- **Build Tool**: Vite
- **Routing**: Vue Router 4
- **State Management**: Pinia
- **Styling**: SCSS (Syntactically Awesome Style Sheets)
- **Markdown Rendering**: `marked`
- **Code Highlighting**: `highlight.js`
- **Icons**: `lucide-vue-next` (replacing raw SVGs for better maintainability)
- **HTTP Client**: Native `fetch` API (for SSE and simple requests)

## 3. Directory Structure
```
src/
├── assets/          # Static assets (icons, global styles)
│   ├── icons/       # SVG icons (if needed, prefer lucide)
│   └── styles/      # Global SCSS (variables, reset, mixins)
├── components/      # Reusable components
│   ├── layout/      # Layout components (Header, Footer)
│   ├── blog/        # Blog specific components (ArticleCard, CodeBlock)
│   └── ai-assistant/ # AI Chatbot components (ChatBox, MessageItem)
├── pages/           # Page components (views)
│   ├── Home.vue     # Landing page
│   ├── ArticleDetail.vue # Article reading page
│   └── ...          # Other pages (Project, Skill etc.)
├── router/          # Vue Router configuration
├── store/           # Pinia stores (chat state, theme)
├── utils/           # Utility functions (markdown parser, API helpers)
├── App.vue          # Root component
└── main.ts          # Entry point
```

## 4. Key Modules

### 4.1 AI Assistant Module
- **State**: Managed by Pinia (`useChatStore`).
- **Communication**: Uses `fetch` with streaming response handling (`ReadableStream`).
- **Data Flow**: User Input -> Store Action -> API Call -> SSE Stream -> Update UI state reactively.

### 4.2 Blog Module
- **Data Source**: Markdown files or mocked JSON data (for MVP).
- **Rendering**:
  - `marked` parses Markdown string to HTML.
  - `highlight.js` processes code blocks within the parsed HTML.
- **Components**: `ArticleCard` for listing, `ArticleDetail` for full view.

## 5. Deployment
- **Platform**: Vercel / Netlify.
- **Configuration**: `vercel.json` (optional rewrite rules for SPA routing).

## 6. Performance Optimization
- **Code Splitting**: Route-level lazy loading.
- **Asset Optimization**: Vite's built-in optimizations.
- **Lazy Loading**: Images and heavy components.
