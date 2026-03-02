# 🧾 Queue Management Application

A simple and clean **customer queue management system** built with React + Vite. It allows staff to add customers to a queue, track their service status in real time, and remove them once done.

---

## 📸 Preview

> A live queue dashboard where you can add customers, move them through service stages (Waiting → Serving → Completed), and remove them from the list.

---

## ✨ Features

- ➕ **Add customers** to the queue with their name and selected service type
- 🔄 **Track status** across three stages: `Waiting` → `Serving` → `Completed`
- ❌ **Remove customers** from the queue at any point
- 🎨 **Color-coded status indicators** for quick visual feedback
- ⚡ Fast and lightweight — built with Vite

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| [React 19](https://react.dev/) | UI framework |
| [Vite](https://vitejs.dev/) | Build tool & dev server |
| [react-icons](https://react-icons.github.io/react-icons/) | Icon library |

---

## 📁 Project Structure

```
src/
├── App.jsx               # Root component — manages queue state
├── App.css               # Global styles
├── main.jsx              # Entry point
└── components/
    ├── QueueForm.jsx     # Form to add a new customer
    └── QueueDisplay.jsx  # Displays the live queue list
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have **Node.js** (v18+) and **npm** installed.

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-username/queue-management.git
cd queue-management

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Then open your browser and go to `http://localhost:5173`

---

## 🧩 How It Works

1. **Add a Customer** — Enter a customer's name and select a service type (`Consultation`, `Payment`, or `Support`) using the form.
2. **Serve** — Click **Serve** to move the customer from `Waiting` to `Serving`.
3. **Complete** — Click **Complete** to mark the customer as `Completed`.
4. **Remove** — Click **Remove** to delete the customer from the queue entirely.

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

1. Fork the project
2. Create your feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m 'Add my feature'`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
