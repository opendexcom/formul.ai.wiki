This document describes how JWT-based authentication should be implemented on the frontend side of the formul.ai project.

---

## 🔐 Token Generation & Usage Flow

### 1. 🔑 User Login

#### Request:
```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

#### Response:
```json
{
  "token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

Token is an RS256-signed JWT containing user info (sub, email, role, exp).

---

### 2. 🗂 Token Storage

- **Preferred**: `localStorage` (simpler to implement)
```ts
localStorage.setItem("token", token);
```

- **Alternative**: `httpOnly` cookie (more secure, requires backend setup)

---

### 3. 🔁 Authenticated Requests

JWT is added to each request as an `Authorization` header:

```ts
fetch("/api/surveys", {
  headers: {
    Authorization: `Bearer ${token}`
  }
})
```

---

## 💻 Required Frontend Code Changes

### ✅ 1. Auth Context (`useAuth`)

Maintain auth state and user info globally:

```tsx
const [token, setToken] = useState<string | null>(() => localStorage.getItem("token"));

const login = async (email, password) => {
  const res = await fetch("/auth/login", {
    method: "POST",
    body: JSON.stringify({ email, password }),
    headers: { "Content-Type": "application/json" },
  });
  const data = await res.json();
  localStorage.setItem("token", data.token);
  setToken(data.token);
};
```

---

### ✅ 2. Protected Routes

Block access to protected pages using a `PrivateRoute` wrapper:

```tsx
function PrivateRoute({ children }) {
  const { token } = useAuth();
  return token ? children : <Navigate to="/login" />;
}
```

---

### ✅ 3. Logout Logic

```ts
localStorage.removeItem("token");
setToken(null);
navigate("/login");
```

---

### ✅ 4. Optional: Decode JWT on client

```ts
import jwtDecode from "jwt-decode";

const payload = jwtDecode(token);
console.log(payload.role); // e.g., "ROLE_USER"
```

---

## 🔁 Optional: Refresh Token Support

- Access token (short-lived) in JS
- Refresh token (long-lived) in httpOnly cookie

On access token expiration:

```http
POST /auth/refresh
→ Receives new token
```

---

## 🧪 Sequence Diagram – Login & Usage

```mermaid
sequenceDiagram
  participant User
  participant Frontend
  participant AuthService
  participant Backend

  User->>Frontend: Enter email/password
  Frontend->>AuthService: POST /auth/login
  AuthService-->>Frontend: { token }
  Frontend->>localStorage: Save token
  Frontend->>Backend: GET /data (Authorization: Bearer <token>)
  Backend->>AuthService: Verify token signature
  Backend-->>Frontend: Protected data
```

---

## ✅ Summary

| Feature                     | Status           |
|-----------------------------|------------------|
| Login form                 | Required         |
| JWT handling               | `localStorage`   |
| Auth context               | Recommended      |
| Token in Authorization     | Mandatory        |
| Role-based rendering       | Optional         |
| Auto-logout on expiry      | Optional future  |
| Refresh token support      | Optional future  |
