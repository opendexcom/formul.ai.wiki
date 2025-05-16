
This document describes the authentication and authorization mechanism used in the formul.ai project.

---

## 🧱 Components Overview

- **auth service (Spring Boot)**  
  Responsible for registering users, logging in, and generating JWT tokens using RS256 (asymmetric) signing. Also exposes a public endpoint for retrieving the RSA public key.

- **NGINX (API Gateway)**  
  Forwards incoming requests to backend services. Does **not** verify JWT — the responsibility is delegated to backend applications.

- **survey service (Spring Boot)**  
  Verifies JWT using a dynamically fetched public RSA key. Applies route-based authorization using Spring Security.

- **processing service (Python)**  
  Verifies JWT using the same public key fetched from auth service. Authorization is enforced at the endpoint level.

---

## 🔐 JWT Structure

**Algorithm**: `RS256`  
**Example Payload**:

```json
{
  "sub": "23e4693c-3975-4d91-a2f2-190993043c1c",
  "email": "user@example.com",
  "role": "ROLE_USER",
  "exp": 1716028000
}
```

---

## 🔁 Request Flow

### 🔑 Login (via auth service)

```plaintext
POST /auth/login
→ Returns: Authorization: Bearer <JWT>
```

### 🚀 Authenticated Request Flow

```plaintext
Frontend → NGINX → Backend (e.g. survey service)
- NGINX forwards the request with Authorization header
- Backend fetches public key (if not cached)
- JWT is verified using RS256
- Authenticated data is attached to request context
```

---

## 🔓 Public vs Protected Endpoints

Each backend decides which endpoints are protected.

### Example (Spring Boot):

```java
http.authorizeHttpRequests(auth -> auth
    .requestMatchers("/auth/**", "/public/**").permitAll()
    .anyRequest().authenticated()
);
```

---

## 🔧 Public Key Distribution

The public RSA key used to verify JWTs is served dynamically by the `auth service`.

### Endpoint:

```
GET /auth/public-key
```

### Response:

```json
{
  "alg": "RS256",
  "pem": "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkq...\n-----END PUBLIC KEY-----"
}
```

Each backend service (e.g. `survey service`, `processing service`) should:
- Fetch the key on startup or on first request
- Cache it in memory with a TTL (e.g. 10 minutes)
- Use it to verify incoming JWTs signed by `auth service`

This allows for safe public key rotation without requiring service restarts.

---

## 🟦 JWT Verification in Spring Boot

### Config File (`application.yml`):

```yaml
jwt:
  public-key-url: http://auth/auth/public-key
```

### Code Snippet:

```java
RestTemplate restTemplate = new RestTemplate();
ResponseEntity<String> response = restTemplate.getForEntity(jwtPublicKeyUrl, String.class);
String pem = objectMapper.readTree(response.getBody()).get("pem").asText();
// Use KeyFactory to load the RSA public key from PEM string
```

---

## 🟨 JWT Verification in Python (e.g. FastAPI)

```python
import requests
from jwt import decode

# Fetch and cache public key
response = requests.get("http://auth/auth/public-key")
pem = response.json()["pem"]
payload = decode(token, pem, algorithms=["RS256"])
```

---

## 📁 public.pem Format

```pem
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkq...
-----END PUBLIC KEY-----
```

---

## ✅ Summary

| Component        | Verifies JWT | Accepts Public Routes | Role-based Access |
|------------------|--------------|------------------------|-------------------|
| NGINX            | ❌           | ✅                      | ❌                |
| auth service     | ✅ (generates) | ✅                    | ✅ (during login) |
| survey service   | ✅           | ✅                      | ✅                |
| processing service | ✅         | ✅                      | ✅                |

