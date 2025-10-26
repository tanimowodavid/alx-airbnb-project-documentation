# Backend Requirement Specification

---

## 🧩 1. User Authentication

### **Overview**

Handles user registration, login, and session management securely using JWT tokens.

### **API Endpoints**

| Method | Endpoint             | Description                     |
| ------ | -------------------- | ------------------------------- |
| POST   | `/api/auth/register` | Register a new user             |
| POST   | `/api/auth/login`    | Authenticate user and issue JWT |
| GET    | `/api/auth/profile`  | Retrieve logged-in user data    |

### **Input / Output**

**Register Input:**

```json
{
  "first_name": "David",
  "last_name": "Tanimowo",
  "email": "david@example.com",
  "password": "StrongPass123!"
}
```

**Output:**

```json
{
  "message": "User registered successfully",
  "user_id": "uuid-usr-001"
}
```

**Login Input:**

```json
{
  "email": "david@example.com",
  "password": "StrongPass123!"
}
```

**Output:**

```json
{
  "token": "jwt_token_here",
  "expires_in": 3600
}
```

### **Validation Rules**

- Email must be unique and valid format.
- Password ≥ 8 chars, with at least one uppercase and symbol.
- Return 400 for invalid credentials.

### **Performance Criteria**

- Auth response ≤ 500ms.
- Tokens expire in 1 hour; refresh supported.

---

## 🏠 2. Property Management

### **Overview**

Allows hosts to create, update, and list their properties.

### **API Endpoints**

| Method | Endpoint               | Description              |
| ------ | ---------------------- | ------------------------ |
| POST   | `/api/properties`      | Add new property         |
| GET    | `/api/properties`      | Retrieve all properties  |
| GET    | `/api/properties/{id}` | Retrieve single property |
| PUT    | `/api/properties/{id}` | Update property details  |
| DELETE | `/api/properties/{id}` | Delete property          |

### **Input / Output**

**Create Property Input:**

```json
{
  "name": "Cozy Apartment",
  "description": "2-bedroom flat in downtown",
  "location": "Lagos, Nigeria",
  "pricepernight": 75.0
}
```

**Output:**

```json
{
  "message": "Property created successfully",
  "property_id": "uuid-prop-001"
}
```

### **Validation Rules**

- Price > 0.
- Name and location required.
- Only authenticated _hosts/admins_ can modify.

### **Performance Criteria**

- Must handle 1000+ concurrent reads.
- Index `host_id` and `location` for faster queries.

---

## 📅 3. Booking System

### **Overview**

Manages reservations, date checks, and payment integration.

### **API Endpoints**

| Method | Endpoint                    | Description          |
| ------ | --------------------------- | -------------------- |
| POST   | `/api/bookings`             | Create a new booking |
| GET    | `/api/bookings`             | Get user’s bookings  |
| PUT    | `/api/bookings/{id}/cancel` | Cancel booking       |

### **Input / Output**

**Booking Input:**

```json
{
  "property_id": "uuid-prop-001",
  "start_date": "2025-12-10",
  "end_date": "2025-12-15"
}
```

**Output:**

```json
{
  "message": "Booking confirmed",
  "booking_id": "uuid-book-001",
  "total_price": 375.0
}
```

### **Validation Rules**

- Dates must not overlap existing bookings.
- Start date < end date.
- Booking only for _confirmed_ properties.

### **Performance Criteria**

- Price calculation ≤ 200ms.
- Support atomic transactions (booking + payment).
- Booking lookups ≤ 300ms with indexes on `property_id` and `user_id`.
