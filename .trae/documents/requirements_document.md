# Requirements Document

## 1. Project Goal
Create a "Minimalist Tech Style Personal Blog" with an integrated AI assistant to showcase the developer's engineering capabilities and AI application experience.

## 2. Target Audience
- Recruiters and Interviewers
- Technical Peers
- Potential Collaborators

## 3. Core Features

### 3.1 Home Page
- **Navigation**: Minimalist top navigation.
- **Profile Section**: Name, Title, Tech Stack summary, Tags.
- **Latest Articles**: Grid display of recent blog posts with title, date, and description.
- **Footer**: Simple copyright and links.

### 3.2 Article Detail Page
- **Content Rendering**: Full Markdown support.
- **Code Highlighting**: Syntax highlighting for code blocks.
- **Responsiveness**: Optimized reading experience on mobile and desktop.
- **Copy Code**: Button to copy code snippets.

### 3.3 AI Assistant (Floating Widget)
- **UI**: Floating icon in the bottom right corner.
- **Interaction**: Click to expand chat window.
- **Chat Interface**: Minimalist message list (User/Assistant bubbles).
- **Functionality**:
  - Pre-defined system prompt (Persona: Developer's Assistant).
  - SSE Streaming response (Typewriter effect).
  - Clear history button.
  - Auto-scroll to bottom.

## 4. Design Requirements (Minimalist Tech Style)
- **Color Palette**:
  - Primary: `#165DFF` (Tech Blue)
  - Secondary: `#36CFC9` (Cyan)
  - Background: `#F5F7FA` (Light Grey) / `#1D2129` (Dark Mode - Optional)
  - Text: `#1D2129` (Primary), `#4E5969` (Secondary)
- **Typography**: Inter / Source Han Sans (Clean, Sans-serif).
- **Visuals**: 1px thin lines, light shadows, hover effects.

## 5. Non-Functional Requirements
- **Performance**: Fast load times (Vite).
- **SEO**: Basic meta tags for visibility.
- **Code Quality**: TypeScript for type safety, modular components.
