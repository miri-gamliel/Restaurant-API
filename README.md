# 🍽️ Restaurant Reservation Management System – RESTful API

## 📌 Project Description
A Back Office system for managing a restaurant or café.  
The system allows:

- Managing customers  
- Managing tables  
- Creating and updating reservations  
- Updating reservation status  
- Checking table availability  

The system is intended for internal staff use.

---

# 🧱 Entities

## **Customer**
Fields:
- `id`
- `name`
- `phone`
- `email` (optional)

---

## **Table**
Fields:
- `id`
- `number`
- `seats`
- `location` (optional)
- `isActive`

---

## **Reservation**
Fields:
- `id`
- `customerId`
- `tableId`
- `dateTime`
- `guestsCount`
- `status` (pending / confirmed / cancelled)
- `notes`

---

# 🔗 REST Routes Mapping

---

## 🟦 Customers

### ➤ Get all customers  
`GET https://restaurant.co.il/customers`

### ➤ Get a customer by ID  
`GET https://restaurant.co.il/customers/{id}`

### ➤ Add a customer  
`POST https://restaurant.co.il/customers`

### ➤ Update a customer  
`PUT https://restaurant.co.il/customers/{id}`

### ➤ Delete a customer  
`DELETE https://restaurant.co.il/customers/{id}`

---

## 🟩 Tables

### ➤ Get all tables  
`GET https://restaurant.co.il/tables`

### ➤ Get a table by ID  
`GET https://restaurant.co.il/tables/{id}`

### ➤ Add a table  
`POST https://restaurant.co.il/tables`

### ➤ Update a table  
`PUT https://restaurant.co.il/tables/{id}`

### ➤ Delete a table  
`DELETE https://restaurant.co.il/tables/{id}`

---

## 🟥 Reservations

### ➤ Get all reservations  
`GET https://restaurant.co.il/reservations`

### ➤ Get a reservation by ID  
`GET https://restaurant.co.il/reservations/{id}`

### ➤ Add a reservation  
`POST https://restaurant.co.il/reservations`

### ➤ Update a reservation  
`PUT https://restaurant.co.il/reservations/{id}`

### ➤ Delete a reservation  
`DELETE https://restaurant.co.il/reservations/{id}`

---

# ⭐ Additional Action – Unique Route  
## Check table availability

### ➤ Check availability by date, time, and number of guests  
`GET https://restaurant.co.il/tables/availability?date=YYYY-MM-DD&time=HH:MM&seats=X`

Example:  
`GET https://restaurant.co.il/tables/availability?date=2025-01-12&time=19:00&seats=4`

The response returns a list of available tables matching the criteria.

---

# ✔️ Summary
This API implements a clear REST structure with three main entities, all required CRUD operations, and one additional unique route as requested.

