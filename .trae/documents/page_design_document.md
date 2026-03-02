# Page Design Document

## 1. Global Styles

* **Font**: Inter, sans-serif.

* **Background**: `#F5F7FA` (Page body).

* **Container Width**: Max 1200px (Desktop), 100% (Mobile).

## 2. Layout

### Header

* Fixed / Sticky at top.

* Logo/Name on Left.

* Navigation Links on Right (Home, Articles, Projects, About).

* Minimalist shadow.

### Footer

* Simple copyright text.

* Social links (GitHub, LinkedIn) if applicable.

* Centered content.

## 3. Pages

### 3.1 Home Page

* **Hero Section**:

  * `h1` Name (24px, Bold, #1D2129)

  * `p` Introduction (16px, #4E5969)

  * `div.tags`: Flex container with pill-shaped tags (`#EBF3FF` bg, `#165DFF` text).

* **Latest Articles Section**:

  * Section Title with underline gradient decoration.

  * Grid layout for Article Cards.

  * "View More" link.

### 3.2 Article Detail Page

* **Header**: Article Title, Date, Category.

* **Content Area**: White background card, shadow, padding.

* **Markdown Styles**:

  * `h2`, `h3`: Clear hierarchy.

  * `pre`: Code blocks with `#F8F9FA` background and copy button.

  * `blockquote`: Left border accent.

### 3.3 AI Assistant Component

* **Collapsed State**:

  * 56x56px circular button.

  * Primary color background (`#165DFF`).

  * Icon centered.

* **Expanded State**:

  * 360x500px panel (Desktop), Full width/height adjusted (Mobile).

  * **Header**: "Personal AI Assistant" title, Close button.

  * **Chat Area**: Scrollable list of messages.

    * User Message: Right aligned, Blue bubble.

    * Assistant Message: Left aligned, Light Blue bubble (`#EBF3FF`).

  * **Input Area**: Text input field, Send button (Icon), Clear button.

## 4. Interactions

* **Hover Effects**: Buttons and links change color/opacity.

* **Transitions**: Smooth fade-in for page load, slide-up for AI assistant panel.

* **Loading State**: "..." animation for AI typing effect.

