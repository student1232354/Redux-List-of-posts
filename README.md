# Redux Posts List

A React + TypeScript application for browsing users and their posts, with the whole application state managed by **Redux**. Data is loaded from the Mate Academy Students API.

[**Live Demo**](https://student1232354.github.io/Redux-List-of-posts/)

---

## Features

- **User Selector**: choose a user from a dropdown to see their posts.
- **Posts Table**: list of posts with ID and title, plus an **Open** button for each post.
- **Centralized State**: users, posts, and selected items are stored in a Redux store and updated through actions and reducers.
- **Server Integration**: all requests go through a typed `FetchClient` (`GET`, `POST`, `PATCH`, `DELETE`).
- **Loading Handling**: an artificial 300 ms delay in the client makes it easy to test loaders and error states.
- **Persistent Data**: a small `localStorage` helper (`read`, `write`, `init`) for saving data between sessions.

---

## Tech Stack & Tools

- **Frontend**: React, TypeScript, HTML5, CSS/SCSS
- **State Management**: Redux (store, actions, reducers) <+ Redux Toolkit
- **API Layer**: Fetch API wrapper (`FetchClient`), optional Axios-based client
- **Backend API**: Mate Academy Students API (`https://mate.academy/students-api`)
- **Environment & Bundling**: Node.js, NPM, Vite
- **Deployment**: GitHub Pages

---

## Getting Started

### Prerequisites
- Modern Web Browser (Chrome, Firefox, Safari, Edge)
- Node.js & NPM installed

### Installation & Run

1. Clone the repository:
   git clone https://github.com/<your-username>/<repo-name>.git

2. Navigate to the project directory:
   cd <repo-name>

3. Install dependencies:
   npm install

4. Start the development server:
   npm start

5. Build for production:
   npm run build

---

## How to Use

- Select a user from the dropdown at the top of the page.
- Browse the list of that user's posts in the table.
- Click **Open** to view the details of a post.

---

## Contributing

1. Fork this repository.
2. Create a feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes (`git commit -m 'Add amazing feature'`).
4. Push to the branch (`git push origin feature/amazing-feature`).
5. Open a Pull Request.
