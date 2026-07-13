# APIForge

APIForge is a polished API-testing workspace inspired by modern developer tools. It provides an efficient request builder, response inspector, collections, history-ready persistence, and developer shortcuts in a dark, focused interface.

## Features

- Send GET, POST, PUT, PATCH, DELETE, OPTIONS, and HEAD requests
- Request tabs for parameters, headers, authorization, bodies, scripts, and tests
- Syntax-highlighted response view with status, timing, size, search, copy, and JSON download
- Collections and example endpoints for JSONPlaceholder, DummyJSON, and Reqres
- Command palette, keyboard shortcuts, toasts, request validation, responsive layout, and cURL import

## Stack

The production-ready next step is to migrate this static prototype into the requested React 18 + Vite application, with Tailwind, Axios, Monaco, React Query, Framer Motion, React Router, and Lucide icons. This project is intentionally dependency-free so it can run directly in any browser.

## Run

Open `index.html` in a modern browser. Use `Ctrl + Enter` to send a request, `Ctrl + S` to save, and `Ctrl + K` for quick actions.

## Folder structure

```
index.html       Application shell
style.css        Theme, responsive layout, and component styling
app.js           Request, response, shortcut, and workspace behavior
README.md        Project documentation
```

## Future improvements

- React/Vite migration and component-level test coverage
- Persistent collection editing and drag-and-drop folders
- Full OAuth, scripts, tests, cookies, and code generation
- Environment variable interpolation and secure secret storage

## Screenshots

Run the app locally and capture the request builder and populated response panel for this section.
