orts # 🌿 Plantsy — Your Plant Store Admin Dashboard

![Demo GIF](./demo.gif)

---

## 🤔 What Even Is This?

Imagine you own a plant shop. You've got dozens of plants — aloes, monsteras, ZZ plants, you name it. Now imagine you need a simple website where you (the admin/owner) can:

- **See all your plants** at a glance
- **Add new plants** when new stock arrives
- **Mark a plant as "sold out"** when it's gone
- **Search for a specific plant** by name without scrolling forever

That's exactly what **Plantsy** is. It's a React-powered admin panel for a plant store. It talks to a small local backend (think of it as a mini-database running on your laptop) to save and fetch plant data.

---

## 🧠 The Big Idea (Feynman Style)

React is just JavaScript that knows how to **watch for changes and update what you see on screen automatically**. When you add a plant via the form, React doesn't reload the whole page — it just updates the list. When you search, it filters the list in real time as you type. That's the magic of **React Hooks** (`useState`, `useEffect`) — they let us keep track of data (state) and react to changes without headaches.

The backend? It's powered by **json-server**, which turns a simple `db.json` file into a fake REST API in seconds. Perfect for learning and building without needing a full server setup.

---

## 🛠️ How to Get It Running (Step by Step)

You'll need **Node.js** installed. If you don't have it, [download it here](https://nodejs.org/).

### 1. Install dependencies

```bash
npm install
```

> This downloads all the libraries the project needs. You only have to do this once.

### 2. Start the backend (your mini-database)

```bash
npm run server
```

> This starts a local server at **http://localhost:6001**. It reads from `db.json` and acts like a real API.

### 3. Start the frontend (the actual React app)

Open a **new terminal tab/window**, then run:

```bash
npm run dev
```

> This starts the React app, usually at **http://localhost:5173**.

### ✅ Quick sanity check

Before using the app, open this in your browser:

👉 [http://localhost:6001/plants](http://localhost:6001/plants)

You should see a list of plants in JSON format. If you do — you're good to go!

---

## 🌱 What Can You Do in the App?

| Feature | What it does |
|---|---|
| **View All Plants** | When the app loads, it fetches all plants from the backend and shows them |
| **Add a New Plant** | Fill in the name, image URL, and price — hit submit and it appears instantly |
| **Mark as Sold Out** | Click the button on a plant card to toggle its stock status |
| **Search** | Type a plant name in the search bar to filter the list in real time |

---

## 🔌 API Reference (How the App Talks to the Backend)

The backend base URL is: `http://localhost:6001`

### `GET /plants` — Fetch all plants

Returns a list of all plants stored in the database.

**Example response:**
```json
[
  {
    "id": 1,
    "name": "Aloe",
    "image": "./images/aloe.jpg",
    "price": 15.99
  },
  {
    "id": 2,
    "name": "ZZ Plant",
    "image": "./images/zz-plant.jpg",
    "price": 25.98
  }
]
```

---

### `POST /plants` — Add a new plant

Sends a new plant to the backend to be saved.

**Required header:**
```js
{ "Content-Type": "application/json" }
```

**What you send (request body):**
```json
{
  "name": "Monstera",
  "image": "./images/monstera.jpg",
  "price": 19.99
}
```

**What you get back:**
```json
{
  "id": 3,
  "name": "Monstera",
  "image": "./images/monstera.jpg",
  "price": 19.99
}
```

---

## 📁 Project Structure (What's Where)

```
plantsy/
├── db.json                  # Your fake database (json-server reads this)
├── public/images/           # Plant images
├── src/
│   ├── components/
│   │   ├── App.jsx          # Root component — holds all the state
│   │   ├── Header.jsx       # Top navbar
│   │   ├── PlantPage.jsx    # Main page layout
│   │   ├── PlantList.jsx    # Renders the list of plant cards
│   │   ├── PlantCard.jsx    # Individual plant card (name, price, stock button)
│   │   ├── NewPlantForm.jsx # Form to add a new plant
│   │   └── Search.jsx       # Search input bar
│   └── main.jsx             # Entry point — mounts React to the DOM
└── package.json             # Project config & scripts
```

---

## 🧪 Running Tests

```bash
npm test
```

Tests are written with **React Testing Library** and live in `src/__tests__/`. They cover:
- Displaying all plants
- Adding a new plant
- Filtering by stock status
- Searching by name

---

## 💡 Technologies Used

- **React** (with Hooks) — UI & state management
- **Vite** — Super fast dev server & bundler
- **json-server** — Lightweight fake REST API
- **React Testing Library** — Component testing

---

> Built with 🌱 and React Hooks. Feel free to fork, clone, and make it your own.
