# 🌍 Countries Explorer

Countries Explorer is an interactive web application that allows users to browse, search, and filter countries from around the world using data provided by the REST Countries API. The application features a clean, responsive interface with support for both dark and light themes, persisted using local storage.

---

## 🚀 Live Demo

👉 

---

## ✨ Features

- 🌐 Browse a global list of countries
- 🔍 Search countries by name
- 🗂 Filter countries by region
- 📄 View detailed country information
- 🧭 Navigate between border countries
- 🌗 Toggle dark and light mode
- 💾 Theme preference saved in local storage
- 📱 Fully responsive layout

---

## 🛠 Tech Stack

- Frontend: JavaScript, React
- Styling: CSS / Styled Components
- Routing: React Router
- API: REST Countries API
- State Management: React Hooks & Context API
- Persistence: Local Storage

---

## 🧠 Application Architecture

The diagram below shows the overall structure and data flow of the application:
flowchart TD:-

    A0 -- "Integrates Theme Provider" --> A1
    A2 -- "Supplies Raw Data" --> A3
    A3 -- "Passes Filtered Data" --> A4
    A4 -- "Pre-populates Detail State" --> A5
    A5 -- "Reads Route Parameters" --> A0
    A3 -- "Applies Query Filter" --> A2
    A1 -- "Styles Application Layout" --> A0


    Installation Steps:-
# Install dependencies
npm install

# Start the development server
npm start

