Below is a complete, ready-to-run React implementation that satisfies the assignment. Copy these files into a Create React App (or Vite) project following the same structure.

---

## /src/api/userService.js
```javascript
// src/api/userService.js
import axios from "axios";

const api = axios.create({
  baseURL: "https://jsonplaceholder.typicode.com",
  timeout: 10000,
});

export const getUsers = async () => {
  const res = await api.get("/users");
  return res.data; // array
};

export const createUser = async (payload) => {
  // JSONPlaceholder returns the object you send + an id (e.g., 11)
  const res = await api.post("/users", payload);
  return res.data; // simulate created user
};

export const updateUser = async (id, payload) => {
  const res = await api.put(`/users/${id}` , payload);
  return res.data; // simulate updated user
};

export const deleteUser = async (id) => {
  await api.delete(`/users/${id}`);
  return true; // simulate success
};
```

---

## /src/hooks/useUsers.js
```javascript
// src/hooks/useUsers.js
import React from "react";
import { getUsers, createUser, updateUser, deleteUser } from "../api/userService";

const UsersContext = React.createContext(null);

export function UsersProvider({ children }) {
  const [users, setUsers] = React.useState([]);
  const [loading, setLoading] = React.useState(false);
  const [error, setError] = React.useState("");
  const [message, setMessage] = React.useState("");

  const loadUsers = React.useCallback(async () => {
    setLoading(true);
    setError("");
    try {
      const data = await getUsers();
      setUsers(data);
    } catch (e) {
      setError("Failed to fetch users. Please try again.");
    } finally {
      setLoading(false);
    }
  }, []);

  React.useEffect(() => {
    loadUsers();
  }, [loadUsers]);

  const addUser = async (user) => {
    setLoading(true);
    setError("");
    try {
      const created = await createUser(user);
      // ensure we have a unique id even if API returns a generic one
      const id = created?.id ?? Date.now();
      setUsers((prev) => [...prev, { id, ...created }]);
      setMessage("User created successfully.");
      return id;
    } catch (e) {
      setError("Failed to create user. Please try again.");
      throw e;
    } finally {
      setLoading(false);
    }
  };

  const editUser = async (id, updates) => {
    setLoading(true);
    setError("");
    try {
      const updated = await updateUser(id, updates);
      setUsers((prev) => prev.map((u) => (u.id === Number(id) ? { ...u, ...updated } : u)));
      setMessage("User updated successfully.");
    } catch (e) {
      setError("Failed to update user. Please try again.");
      throw e;
    } finally {
      setLoading(false);
    }
  };

  const removeUser = async (id) => {
    setLoading(true);
    setError("");
    try {
      await deleteUser(id);
      setUsers((prev) => prev.filter((u) => u.id !== Number(id)));
      setMessage("User deleted successfully.");
    } catch (e) {
      setError("Failed to delete user. Please try again.");
      throw e;
    } finally {
      setLoading(false);
    }
  };

  const clearMessage = () => setMessage("");
  const clearError = () => setError("");

  const value = {
    users,
    loading,
    error,
    message,
    addUser,
    editUser,
    removeUser,
    clearMessage,
    clearError,
  };

  return <UsersContext.Provider value={value}>{children}</UsersContext.Provider>;
}

export const useUsers = () => {
  const ctx = React.useContext(UsersContext);
  if (!ctx) throw new Error("useUsers must be used within UsersProvider");
  return ctx;
};
```

---

## /src/components/common/Spinner.jsx
```javascript
// src/components/common/Spinner.jsx
import React from "react";
import "./spinner.css";

export default function Spinner() {
  return (
    <div className="spinner-wrap" role="status" aria-live="polite">
      <div className="spinner" />
      <span className="sr-only">Loading...</span>
    </div>
  );
}
```

## /src/components/common/spinner.css
```css
/* src/components/common/spinner.css */
.spinner-wrap { display:flex; align-items:center; gap:.75rem; }
.spinner { width:18px; height:18px; border-radius:50%; border:3px solid #ddd; border-top-color:#111827; animation:spin 1s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }
.sr-only { position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip:rect(0,0,0,0); border:0; }
```

## /src/components/common/ErrorMessage.jsx
```javascript
// src/components/common/ErrorMessage.jsx
import React from "react";

export default function ErrorMessage({ message, onClose }) {
  if (!message) return null;
  return (
    <div className="alert error" role="alert">
      <span>{message}</span>
      {onClose && (
        <button className="link" onClick={onClose} aria-label="Dismiss error">✕</button>
      )}
    </div>
  );
}
```

## /src/components/common/Toast.jsx
```javascript
// src/components/common/Toast.jsx
import React, { useEffect } from "react";

export default function Toast({ message, onClose, duration = 2500 }) {
  useEffect(() => {
    if (!message) return;
    const t = setTimeout(() => onClose?.(), duration);
    return () => clearTimeout(t);
  }, [message, duration, onClose]);

  if (!message) return null;
  return (
    <div className="toast" role="status" aria-live="polite">
      {message}
    </div>
  );
}
```

---

## /src/components/users/UserForm.jsx
```javascript
// src/components/users/UserForm.jsx
import React from "react";

const initial = { name: "", email: "", phone: "" };

export default function UserForm({ defaultValues = initial, onSubmit, submitting }) {
  const [form, setForm] = React.useState({ ...initial, ...defaultValues });
  const [errors, setErrors] = React.useState({});

  React.useEffect(() => { setForm({ ...initial, ...defaultValues }); }, [defaultValues]);

  const handleChange = (e) => {
    const { name, value } = e.target;
    setForm((f) => ({ ...f, [name]: value }));
  };

  const validate = () => {
    const errs = {};
    if (!form.name.trim()) errs.name = "Name is required";
    if (!form.email.trim()) errs.email = "Email is required";
    if (!/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(form.email)) errs.email = errs.email || "Enter a valid email";
    if (!form.phone.trim()) errs.phone = "Phone is required";
    setErrors(errs);
    return Object.keys(errs).length === 0;
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    if (!validate()) return;
    onSubmit?.(form);
  };

  return (
    <form className="card" onSubmit={handleSubmit} noValidate>
      <div className="field">
        <label htmlFor="name">Name</label>
        <input id="name" name="name" value={form.name} onChange={handleChange} placeholder="John Doe" />
        {errors.name && <p className="help error">{errors.name}</p>}
      </div>
      <div className="field">
        <label htmlFor="email">Email</label>
        <input id="email" name="email" type="email" value={form.email} onChange={handleChange} placeholder="john@example.com" />
        {errors.email && <p className="help error">{errors.email}</p>}
      </div>
      <div className="field">
        <label htmlFor="phone">Phone</label>
        <input id="phone" name="phone" value={form.phone} onChange={handleChange} placeholder="(555) 010-1234" />
        {errors.phone && <p className="help error">{errors.phone}</p>}
      </div>
      <div className="actions">
        <button type="submit" disabled={submitting}>
          {submitting ? "Saving..." : "Save"}
        </button>
      </div>
    </form>
  );
}
```

## /src/components/users/UserItem.jsx
```javascript
// src/components/users/UserItem.jsx
import React from "react";
import { Link } from "react-router-dom";

export default function UserItem({ user, onDelete }) {
  return (
    <tr>
      <td>{user.name}</td>
      <td>{user.email}</td>
      <td>{user.phone}</td>
      <td className="nowrap">
        <Link className="btn ghost" to={`/edit-user/${user.id}`}>Edit</Link>
        <button className="btn danger" onClick={() => onDelete(user.id)}>Delete</button>
      </td>
    </tr>
  );
}
```

## /src/components/users/UserList.jsx
```javascript
// src/components/users/UserList.jsx
import React from "react";
import { Link } from "react-router-dom";
import UserItem from "./UserItem";
import Spinner from "../common/Spinner";

export default function UserList({ users, loading, onDelete }) {
  return (
    <div className="card">
      <div className="list-header">
        <h2>Users</h2>
        <Link to="/add-user" className="btn primary">+ Add User</Link>
      </div>

      {loading ? (
        <Spinner />
      ) : users?.length ? (
        <div className="table-wrap">
          <table className="table">
            <thead>
              <tr>
                <th>Name</th>
                <th>Email</th>
                <th>Phone</th>
                <th>Actions</th>
              </tr>
            </thead>
            <tbody>
              {users.map((u) => (
                <UserItem key={u.id} user={u} onDelete={onDelete} />
              ))}
            </tbody>
          </table>
        </div>
      ) : (
        <p>No users found.</p>
      )}
    </div>
  );
}
```

---

## /src/pages/HomePage.jsx
```javascript
// src/pages/HomePage.jsx
import React from "react";
import { useUsers } from "../hooks/useUsers";
import UserList from "../components/users/UserList";
import ErrorMessage from "../components/common/ErrorMessage";
import Toast from "../components/common/Toast";

export default function HomePage() {
  const { users, loading, error, message, removeUser, clearMessage, clearError } = useUsers();

  return (
    <div className="container">
      <ErrorMessage message={error} onClose={clearError} />
      <Toast message={message} onClose={clearMessage} />
      <UserList users={users} loading={loading} onDelete={removeUser} />
    </div>
  );
}
```

## /src/pages/AddUserPage.jsx
```javascript
// src/pages/AddUserPage.jsx
import React from "react";
import { useNavigate } from "react-router-dom";
import { useUsers } from "../hooks/useUsers";
import UserForm from "../components/users/UserForm";

export default function AddUserPage() {
  const navigate = useNavigate();
  const { addUser, loading, clearError } = useUsers();

  const handleSubmit = async (data) => {
    try {
      await addUser(data);
      navigate("/");
    } catch (_) {}
  };

  React.useEffect(() => () => clearError(), [clearError]);

  return (
    <div className="container">
      <h2>Add User</h2>
      <UserForm onSubmit={handleSubmit} submitting={loading} />
    </div>
  );
}
```

## /src/pages/EditUserPage.jsx
```javascript
// src/pages/EditUserPage.jsx
import React from "react";
import { useNavigate, useParams } from "react-router-dom";
import { useUsers } from "../hooks/useUsers";
import UserForm from "../components/users/UserForm";
import Spinner from "../components/common/Spinner";

export default function EditUserPage() {
  const { id } = useParams();
  const navigate = useNavigate();
  const { users, editUser, loading } = useUsers();

  const user = users.find((u) => String(u.id) === String(id));

  const handleSubmit = async (data) => {
    try {
      await editUser(id, data);
      navigate("/");
    } catch (_) {}
  };

  if (!user) {
    return (
      <div className="container">
        <Spinner />
      </div>
    );
  }

  return (
    <div className="container">
      <h2>Edit User</h2>
      <UserForm defaultValues={user} onSubmit={handleSubmit} submitting={loading} />
    </div>
  );
}
```

---

## /src/App.jsx
```javascript
// src/App.jsx
import React from "react";
import { Routes, Route, Link, NavLink } from "react-router-dom";
import HomePage from "./pages/HomePage";
import AddUserPage from "./pages/AddUserPage";
import EditUserPage from "./pages/EditUserPage";

export default function App() {
  return (
    <div>
      <header className="navbar">
        <Link to="/" className="brand">UserMgmt</Link>
        <nav>
          <NavLink to="/" end>Home</NavLink>
          <NavLink to="/add-user">Add User</NavLink>
        </nav>
      </header>

      <main className="main">
        <Routes>
          <Route path="/" element={<HomePage />} />
          <Route path="/add-user" element={<AddUserPage />} />
          <Route path="/edit-user/:id" element={<EditUserPage />} />
        </Routes>
      </main>

      <footer className="footer">JSONPlaceholder demo • React + Router + Axios</footer>
    </div>
  );
}
```

## /src/index.js
```javascript
// src/index.js
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import App from "./App";
import { UsersProvider } from "./hooks/useUsers";
import "./index.css";

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(
  <React.StrictMode>
    <BrowserRouter>
      <UsersProvider>
        <App />
      </UsersProvider>
    </BrowserRouter>
  </React.StrictMode>
);
```

## /src/index.css
```css
/* src/index.css */
:root{
  --bg:#0b1020;           /* dark gradient base */
  --bg2:#111827;          /* slate-900 */
  --card:#1f2937;         /* slate-800 */
  --text:#e5e7eb;         /* slate-200 */
  --muted:#9ca3af;        /* slate-400 */
  --primary:#60a5fa;      /* blue-400 */
  --danger:#ef4444;       /* red-500 */
  --success:#34d399;      /* emerald-400 */
}
*{box-sizing:border-box}
html,body,#root{height:100%}
body{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,Helvetica,Arial,sans-serif;background:linear-gradient(180deg,var(--bg),var(--bg2));color:var(--text)}

.navbar{display:flex;align-items:center;justify-content:space-between;padding:12px 16px;position:sticky;top:0;background:rgba(17,24,39,.7);backdrop-filter:blur(6px);border-bottom:1px solid rgba(255,255,255,.06)}
.brand{font-weight:700;letter-spacing:.3px;color:var(--text);text-decoration:none}
.navbar nav{display:flex;gap:14px}
.navbar a{color:var(--muted);text-decoration:none;padding:6px 8px;border-radius:10px}
.navbar a.active{color:var(--text);background:rgba(255,255,255,.06)}

.main{max-width:1000px;margin:24px auto;padding:0 16px}
.container{display:flex;flex-direction:column;gap:16px}

.card{background:var(--card);border:1px solid rgba(255,255,255,.06);border-radius:16px;padding:16px;box-shadow:0 6px 24px rgba(0,0,0,.25)}

.field{display:flex;flex-direction:column;gap:6px;margin-bottom:12px}
.field label{font-size:.9rem;color:var(--muted)}
.field input{padding:10px 12px;border-radius:12px;border:1px solid rgba(255,255,255,.12);background:rgba(255,255,255,.02);color:var(--text)}
.help.error{color:#fecaca;font-size:.85rem;margin:0}

.actions{display:flex;gap:8px}
button,.btn{cursor:pointer;border:1px solid rgba(255,255,255,.14);padding:8px 12px;border-radius:12px;background:rgba(255,255,255,.03);color:var(--text)}
button:disabled{opacity:.6;cursor:not-allowed}
.btn.primary{background:linear-gradient(180deg,#2563eb,#1d4ed8);border:none}
.btn.ghost{background:transparent}
.btn.danger{background:rgba(239,68,68,.15);border-color:rgba(239,68,68,.35);color:#fecaca}

.table-wrap{width:100%;overflow:auto}
.table{width:100%;border-collapse:separate;border-spacing:0;min-width:700px}
.table th,.table td{padding:12px 10px;text-align:left;border-bottom:1px solid rgba(255,255,255,.06)}
.table thead th{position:sticky;top:0;background:rgba(31,41,55,.95);}
.nowrap{white-space:nowrap}

.list-header{display:flex;align-items:center;justify-content:space-between;margin-bottom:8px}

.alert{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:12px 14px;border-radius:12px}
.alert.error{background:rgba(239,68,68,.15);border:1px solid rgba(239,68,68,.35);color:#fecaca}
.alert .link{background:transparent;border:none;color:inherit;cursor:pointer}

.toast{position:fixed;right:16px;bottom:16px;background:rgba(52,211,153,.15);border:1px solid rgba(52,211,153,.35);color:#d1fae5;padding:10px 14px;border-radius:12px;box-shadow:0 8px 24px rgba(0,0,0,.35)}

.footer{max-width:1000px;margin:40px auto;padding:16px;color:var(--muted);text-align:center}

/* Responsive */
@media (max-width: 640px){
  .table{min-width:unset}
  .navbar nav{gap:8px}
}
```

---

## Optional: /src/components/common/ErrorBoundary.jsx (advanced)
```javascript
// src/components/common/ErrorBoundary.jsx
import React from "react";

export default class ErrorBoundary extends React.Component {
  constructor(props){
    super(props);
    this.state = { hasError: false };
  }
  static getDerivedStateFromError(){ return { hasError: true }; }
  componentDidCatch(error, info){ console.error(error, info); }
  render(){
    if (this.state.hasError) return <div className="card">Something went wrong.</div>;
    return this.props.children;
  }
}
```

---

## README (quick start)
```md
# User Management CRUD (React + JSONPlaceholder)

## Scripts
npm install
npm start

## Routes
/            -> Users list
/add-user    -> Create user
/edit-user/:id -> Edit user

## Notes
- API calls simulate persistence. State is updated locally for instant UX.
- Includes: loading states, error handling, success toasts, responsive styling.
```

---

### How to use
1. Create the app: `npx create-react-app user-management-app` (or Vite).
2. Replace `src` with the files above (keep `index.html` as-is).
3. `npm install axios react-router-dom`.
4. `npm start`.

This meets all core tasks, routing, responsiveness, loading/error UX, and clean structure from the brief.

