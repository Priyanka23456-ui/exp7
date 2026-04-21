# 🛍️ Product Manager App

A modern web application built with Next.js that allows users to manage a list of products. Users can add, update, and delete products, with all data persisted in the browser using localStorage.

---

## 🚀 Features

* 📦 View a list of products
* ➕ Add new products dynamically
* ✏️ Update product quantity
* ❌ Delete products
* 💾 Persistent storage using localStorage
* ⚡ Fast and responsive UI
* 🔄 State management with Zustand

---

## 🛠️ Tech Stack

| Technology      | Purpose                      |
| --------------- | ---------------------------- |
| Next.js 16      | React framework (App Router) |
| React 19        | UI library                   |
| TypeScript      | Type safety                  |
| Tailwind CSS v4 | Styling                      |
| Zustand v5      | State management             |
| shadcn/ui       | UI components                |
| localStorage    | Data persistence             |

---

## 📁 Project Structure

```
app/
│── layout.tsx        # Root layout
│── page.tsx          # Main page

components/
│── ProductList.tsx   # Displays all products
│── ProductItem.tsx   # Single product component
│── ui/               # Reusable UI components

store/
│── useProductStore.ts # Zustand store

lib/
│── utils.ts          # Utility functions
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```
git clone <your-repo-link>
cd product-manager
```

### 2. Install dependencies

Using pnpm:

```
pnpm install
```

Or npm:

```
npm install
```

### 3. Install required packages

```
pnpm add zustand

pnpm dlx shadcn@latest init
pnpm dlx shadcn@latest add button
pnpm dlx shadcn@latest add input
pnpm dlx shadcn@latest add spinner
```

### 4. Run the development server

```
pnpm dev
```

Open in browser:

```
http://localhost:3000
```

---

## 🧠 Key Concepts

### Zustand State Management

* Lightweight alternative to Redux
* Global state stored in a single store
* Components subscribe only to required data

### Persistence with localStorage

* Data is saved in browser storage
* Survives page reloads
* Implemented using Zustand `persist` middleware

### Hydration Handling

* Prevents UI mismatch during initial load
* Uses a `hydrated` flag to ensure data is loaded before rendering

---

## 🔄 How It Works

1. App loads with initial product data
2. Zustand checks localStorage:

   * If data exists → loads saved products
   * Else → uses default products
3. User actions (add/update/delete):

   * Update Zustand store
   * Automatically saved to localStorage
4. UI updates instantly

---

## 📌 Example Functionalities

* Click **Add** → Creates a new product
* Change quantity → Click **Save**
* Click **Delete** → Removes product

---

## ⚠️ Known Limitations

* No backend (data stored only in browser)
* No authentication
* No product editing beyond quantity

---

## 🚀 Future Improvements

* Add backend (MongoDB / Firebase)
* User authentication
* Product categories & filtering
* Price editing
* Responsive enhancements

---

## 👨‍💻 Author

Developed as part of a learning project to understand:

* State management
* Persistence
* Modern React architecture

---

## 📄 License

This project is for educational purposes.
