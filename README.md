# Redux Learning Guide 📘

This repository is a practice space to learn and implement **Redux** with React.

---

## 🔥 What is Redux?
Redux is a **predictable state management library** for JavaScript apps.  
It helps manage state in a **single source of truth (store)** instead of passing props down multiple levels (**prop drilling**).

---

## ⚡ Why Use Redux?
- Centralized state management.
- Predictable state updates (through actions & reducers).
- Easier debugging with Redux DevTools.
- Scales well for large applications.
- Middleware support for async tasks (e.g., API calls with `redux-thunk`).

---

## 🛠️ Redux Core Concepts
1. **Store** → Holds the entire application state.  
2. **Action** → Describes *what happened* (e.g., `{ type: "ADD_TODO", payload: "Learn Redux" }`).  
3. **Reducer** → A pure function that updates state based on action.  
4. **Dispatch** → Sends actions to the reducer.  
5. **Selector** → Reads specific parts of state from the store.  

---

## 🚀 Redux Flow
```txt
Dispatch(Action) → Reducer → New State → UI Updates
