# 🪐 LeMani | Little Portfolio

> A dark-themed, responsive personal portfolio built with **HTML5, CSS3, and Vanilla JavaScript**, featuring an interactive modal, glassmorphism effects, animated components, and modern gradient styling.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=github&logoColor=white)

---

## 🖤 About The Project

**LeMani | Little Portfolio** is a personal front-end practice project created to explore modern web design, JavaScript fundamentals, DOM manipulation, event handling, CSS positioning, and interactive user interfaces.

The project introduces my personal and professional background as a **UI/UX Designer, Front-End Developer, and Computer Science Master's student specializing in Soft Computing and Artificial Intelligence.**

The website combines a dark visual identity with gradient typography, interactive content cards, smooth animations, and a custom modal window.

Unlike a purely static HTML and CSS project, this experiment introduces JavaScript to control the behavior of interface elements and create meaningful user interactions.

The entire website is built using native web technologies, without relying on external frameworks or JavaScript libraries.

---

## 🌐 Live Demo

🪐 **[View the Live Website](https://manibagherinezhad-ops.github.io/lemani-little-portfolio/)**

---

## ✨ Features

- 👤 **Personal Portfolio**  
  Eight content sections introducing my background, education, skills, interests, projects, and professional direction.

- 🪟 **Interactive Modal Window**  
  A custom pop-up introducing LeMani, controlled through JavaScript.

- 🖱️ **JavaScript Event Handling**  
  Click-based interactions for opening and closing the modal window.

- 🌫️ **Background Blur Effect**  
  A full-screen overlay that blurs and darkens the page behind the modal.

- 💎 **Glassmorphism-Inspired Design**  
  Semi-transparent surfaces, subtle borders, and layered visual effects.

- 🎞️ **Animated Modal Entrance**  
  Smooth fade-in, scaling, and vertical movement when the modal opens.

- ❎ **Interactive Close Button**  
  An animated close button featuring rotation and color transitions on hover.

- 🎯 **Click Outside to Close**  
  Clicking the background overlay closes the modal without affecting its content.

- 🌌 **Dark Gradient Background**  
  Layered radial gradients combining black, navy, blue, and purple tones.

- 🔠 **Gradient Typography**  
  Large, responsive typography with a custom gradient text effect.

- 🃏 **Interactive Content Cards**  
  Semi-transparent content containers featuring hover animations and border transitions.

- 💫 **Animated Call-to-Action Button**  
  A gradient button with glowing shadows, hover scaling, and active states.

- 📱 **Responsive Layout**  
  Fluid dimensions, responsive typography, and media queries for smaller screens.

- 🎨 **Custom Scrollbar**  
  A styled scrollbar designed to match the dark visual identity of the website.

- ♿ **Reduced Motion Support**  
  CSS media queries respect the user's reduced-motion preferences.

- 📦 **Lightweight Architecture**  
  HTML, CSS, and JavaScript are contained within a single HTML file.

- 🚀 **GitHub Pages Deployment**  
  The project is publicly accessible through GitHub Pages.

---

## 🛠️ Built With

- 🌐 **HTML5**
- 🎨 **CSS3**
- ⚡ **Vanilla JavaScript**
- 🧠 **DOM Manipulation**
- 🖱️ **JavaScript Event Handling**
- 📐 **CSS Flexbox**
- 📍 **CSS Positioning**
- 📱 **CSS Media Queries**
- 🌈 **CSS Gradients**
- 🌫️ **CSS Backdrop Filters**
- 💎 **Glassmorphism**
- 🎞️ **CSS Transitions**
- ✨ **CSS Keyframe Animations**
- 🔠 **Responsive Typography**
- 🚀 **GitHub Pages**

---

## 📂 Project Structure

```text
lemani-little-portfolio/
│
├── index.html
│
└── README.md
```

The entire website is contained within `index.html`, including:

- HTML page structure
- Internal CSS styling
- JavaScript functions
- Personal portfolio content
- Interactive modal component
- Responsive design rules
- CSS animations and transitions

No external dependencies, package managers, or build tools are required.

---

## ⚡ How It Works

The main interactive component of the project is a custom modal window built using HTML, styled with CSS, and controlled by JavaScript.

The modal consists of three main elements:

| Element | Class | Responsibility |
|---|---|---|
| 🪟 Modal Container | `.popup` | Covers the viewport and centers the modal |
| 🌫️ Background Overlay | `.page` | Blurs and darkens the background |
| 💎 Modal Content | `.mos` | Displays the main pop-up content |

Initially, the modal container is hidden using CSS:

```css
.popup {
    display: none;
}
```

When the user clicks the main button, a JavaScript function changes the display property of the modal container.

```javascript
function $baz() {
    document.querySelector('.popup').style.display = 'flex'
}
```

This makes the modal visible while preserving its Flexbox-based centering.

The modal can be closed using the following function:

```javascript
function $basteh() {
    document.querySelector('.popup').style.display = 'none'
}
```

The closing function is triggered when the user clicks either the close button or the background overlay.

This implementation demonstrates how JavaScript can select HTML elements and dynamically modify their CSS properties.

---

## 🧠 JavaScript Concepts

This project explores several fundamental JavaScript concepts.

| Concept | Implementation |
|---|---|
| 🎯 DOM Selection | `document.querySelector()` |
| ⚡ Functions | `function $baz()` |
| ⚡ Functions | `function $basteh()` |
| 🖱️ Click Events | `onclick` |
| 🎨 Dynamic Styling | `.style.display` |
| 🪟 Visibility Control | `display: none` |
| 📐 Layout Activation | `display: flex` |

### 🔄 Interaction Flow

```text
User Clicks Button
        │
        ▼
Execute $baz()
        │
        ▼
Select .popup
        │
        ▼
Change display to flex
        │
        ▼
Modal Opens
        │
        ▼
Click X or Background
        │
        ▼
Execute $basteh()
        │
        ▼
Change display to none
        │
        ▼
Modal Closes
```

The project demonstrates the distinction between the element that triggers an event and the element that is modified by JavaScript.

All visual animations are handled by CSS, while JavaScript is responsible for controlling the visibility of the modal.

---

## 🪟 Modal Architecture

The modal uses a layered HTML structure:

```html
<div class="popup">
    <div class="page" onclick="$basteh()"></div>

    <div class="mos">
        <span onclick="$basteh()">X</span>
        <span>I'm LeMani.</span>
    </div>
</div>
```

The `.popup` container uses fixed positioning to cover the entire viewport.

The `.page` element creates the background blur effect using `backdrop-filter`.

The `.mos` element is positioned above the overlay using `z-index` and contains the visible modal content.

```text
┌─────────────────────────────────┐
│            Viewport             │
│                                 │
│        Background Overlay       │
│                                 │
│    ╭───────────────────────╮    │
│    │                     X │    │
│    │                       │    │
│    │     I'm LeMani.       │    │
│    │                       │    │
│    ╰───────────────────────╯    │
│                                 │
└─────────────────────────────────┘
```

Flexbox keeps the main content centered horizontally and vertically, while absolute positioning places the close button independently in the top-right corner.

---

## 📱 Responsive Design

The project combines **fluid CSS values, Flexbox, responsive typography, and CSS media queries** to adapt to different screen sizes.

| Device | Breakpoint | Layout Behavior |
|---|---|---|
| 🖥️ Desktop | Above 600px | Large gradient heading, spacious content cards, and centered modal |
| 📱 Mobile | Up to 600px | Reduced padding, compact typography, full-width content cards, and adjusted modal dimensions |

Responsive techniques used throughout the project include:

- `clamp()` for fluid typography
- Percentage-based widths
- `max-width` for content containers
- Flexible modal dimensions
- Viewport-based height restrictions
- Responsive padding and spacing
- CSS media queries
- Flexbox alignment
- Overflow management

The objective is to preserve the project's visual identity while maintaining readability and usability across different screen sizes.

---

## 📐 CSS Techniques

The project explores a variety of modern CSS styling and layout techniques:

### 📍 Positioning & Layout

- `position: relative`
- `position: absolute`
- `position: fixed`
- `inset`
- `z-index`
- `display: flex`
- `justify-content`
- `align-items`
- `flex-direction`
- `gap`
- `overflow`

### 🎨 Visual Styling

- `linear-gradient()`
- `radial-gradient()`
- `background-clip`
- `backdrop-filter`
- `rgba()`
- `box-shadow`
- `border-radius`
- `background-attachment`
- `letter-spacing`

### 🎞️ Animations & Interactions

- `transition`
- `transform`
- `translateY()`
- `scale()`
- `rotate()`
- `opacity`
- `@keyframes`
- `animation`
- `cubic-bezier()`
- `:hover`
- `:active`

### 📱 Responsive Styling

- `@media`
- `clamp()`
- `max-width`
- `min-height`
- `max-height`
- Viewport units
- `prefers-reduced-motion`

### 🧩 CSS Selectors & Nesting

- `:first-child`
- `:last-child`
- `::before`
- `::after`
- `::selection`
- Child combinators
- Native CSS nesting
- Custom scrollbar pseudo-elements

The combination of these techniques creates a visually engaging interface without requiring a CSS framework.

---

## 🎨 Design Direction

**LeMani | Little Portfolio** follows a dark, atmospheric design direction inspired by modern digital portfolios, futuristic interfaces, and glassmorphism.

The visual composition combines deep background colors with purple and blue lighting, oversized gradient typography, rounded content containers, and controlled motion.

Rather than relying on decorative images, the website uses CSS gradients, typography, shadows, and transparency to establish its visual identity.

### 🌈 Color Palette

| Color | HEX | Usage |
|---|---|---|
| Midnight Black | `#090910` | Main background |
| Deep Purple | `#28204C` | Background gradient |
| Deep Navy | `#142B46` | Secondary background gradient |
| Electric Violet | `#7953E8` | Primary accent |
| Royal Blue | `#4169E1` | Button gradient |
| Soft Lavender | `#A89AFF` | Heading gradient |
| Cloud Gray | `#AAAABB` | Body typography |
| Rose Red | `#E85070` | Close button hover |

The design focuses on:

- Dark visual aesthetics
- Strong typographic hierarchy
- Soft ambient lighting
- Layered surfaces
- Minimal visual distractions
- Smooth micro-interactions
- Consistent spacing
- Responsive composition

The modal acts as the primary interactive experience, combining JavaScript functionality with CSS-based visual effects.

---

## 🚀 Getting Started

This project does not require installation, external libraries, or a build process.

Clone the repository:

```bash
git clone https://github.com/manibagherinezhad-ops/lemani-little-portfolio.git
```

Navigate to the project directory:

```bash
cd lemani-little-portfolio
```

Open `index.html` in your preferred web browser.

You can also use the Live Server extension in Visual Studio Code for local development.

---

## 🎯 Purpose

This project was created as a **front-end practice project** to improve skills in:

- HTML document structure
- Modern CSS styling
- JavaScript fundamentals
- DOM manipulation
- Writing JavaScript functions
- Handling click events
- Dynamically modifying CSS properties
- Creating custom modal windows
- Understanding CSS positioning
- Managing element visibility
- Working with multiple visual layers
- Flexbox alignment
- CSS animations and transitions
- Responsive web design
- Gradient backgrounds
- Glassmorphism effects
- Visual hierarchy
- Personal branding
- Deploying static websites using GitHub Pages

The main objective is to understand how **HTML, CSS, and JavaScript work together** to transform a static webpage into an interactive digital experience.

---

## 🔮 Future Improvements

Possible improvements for future versions include:

- ⌨️ Keyboard-based modal interactions
- ♿ Improved modal accessibility and focus management
- 🎞️ Animated modal closing transitions
- 🌓 Light and dark theme switching
- 🖼️ Dedicated project showcase
- 🔗 Social media integration within the website
- 📬 Interactive contact section
- 📜 Scroll-driven animations
- 📂 Separate HTML, CSS, and JavaScript files

These features represent potential next steps and are not part of the current implementation.

---

## 👨‍💻 Author

### Mani Bagherinezhad

**UI/UX Designer & Front-End Developer**

**M.Sc. Student in Computer Science | Soft Computing & Artificial Intelligence**

Interested in the intersection of design, web development, computer science, and intelligent systems.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/manibagherinezhad-ops)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mani-bagherinezhad-641217350/)

[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/manibagherinezhad_dev/)

---

## 🧑‍🏫 Mentor

### Parsa Ghorbanian

**Web Design & Front-End Development Mentor**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/parsaGhorbanian)

[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/parsa_ghorbanian_web/)

[![Web Design Course](https://img.shields.io/badge/Web_Design_Course-4285F4?style=for-the-badge&logo=google-chrome&logoColor=white)](https://trainingsitedesign.ir/learn-web-design/)

---

## 📖 Educational Note

This project was created for educational and personal portfolio purposes.

It represents a practical step in exploring JavaScript, interactive interface development, modern CSS techniques, and responsive web design.

The project is intentionally lightweight and avoids external frameworks to emphasize the fundamentals of front-end development.

---

## ⭐ Support

If you find this project interesting or useful, consider giving the repository a star.

Feedback and suggestions are always welcome.

---

### 🪐 *A little portfolio. A curious mind. A world to build.*

**Made with HTML, CSS, JavaScript & 🖤**

**Designed and developed by LeMani.**
