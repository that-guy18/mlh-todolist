# MLH To-Do List App

A clean, responsive, single-file to-do list web application built with vanilla HTML, CSS, and JavaScript. No dependencies, no build steps — just open and use.

## Features

- **Add tasks** via the input field (supports up to 200 characters per task)
- **Complete tasks** by clicking the checkbox next to each item
- **Delete tasks** individually with the × button
- **Clear all completed** tasks in one click
- **Filter tasks** by All, Active, or Completed
- **Task counter** showing the number of active items remaining
- **Persistent storage** — tasks are saved to the browser's `localStorage` and survive page reloads
- **Keyboard support** — press `Enter` to add a task; navigate checkboxes with `Space` or `Enter`
- **Accessible** — proper ARIA roles and attributes for screen readers
- **Responsive design** — works on desktop and mobile browsers

## Getting Started

No installation or build process required.

1. **Clone the repository**

   ```bash
   git clone https://github.com/that-guy18/mlh-todolist.git
   cd mlh-todolist
   ```

2. **Open the app**

   Simply open `index.html` in any modern web browser:

   ```bash
   # macOS
   open index.html

   # Linux
   xdg-open index.html

   # Windows
   start index.html
   ```

   Alternatively, serve it with a local HTTP server:

   ```bash
   python3 -m http.server 8000
   # Then visit http://localhost:8000
   ```

## Usage

| Action | How to do it |
|--------|--------------|
| Add a task | Type in the input box and press **Enter** or click **Add** |
| Complete a task | Click the circle checkbox to the left of the task |
| Delete a task | Click the **×** button to the right of the task |
| Filter tasks | Click **All**, **Active**, or **Completed** |
| Clear completed | Click the **Clear Completed** button at the bottom |

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 |
| Styling | CSS3 (embedded, Flexbox, CSS animations) |
| Logic | Vanilla JavaScript (ES6+) |
| Persistence | Browser `localStorage` |
| Dependencies | **None** |

## Browser Support

Works in any modern browser that supports `localStorage` and ES6:

- Google Chrome
- Mozilla Firefox
- Apple Safari
- Microsoft Edge

## Project Structure

```
mlh-todolist/
└── index.html   # Complete application (HTML + CSS + JavaScript)
```

