# Inventory Management System

This is a small Spring Boot project to manage inventory items.  
I built it to practice CRUD APIs with Spring Boot, JPA, and H2 Database.  
Postman is used to test all REST APIs.

---

## Features
- Add new inventory items (POST API)
- View all items (GET API)
- Update item details (PUT API)
- Delete item (DELETE API)
- In-memory H2 database for demo

---

## Tech Stack
- Java 21
- Spring Boot 3
- Spring Data JPA
- H2 Database
- Postman (for API testing)

---

## How to Run (Local)

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/inventory-management.git
   cd inventory-management
2. Run the app
   ```bash
   ./mvnw spring-boot:run
Or open in IDE (IntelliJ Idea)and run Inventory1Application.java.
The app runs on port 8086

API Endpoints

> GET /inventory → get all items

> POST /inventory → add a new item

> PUT /inventory/{id} → update item by id

> DELETE /inventory/{id} → delete item by id

Example :-
       
      {
        "name": "iPhone",
        "quantity": 1,
        "price": 51000.0
      }
>> Screenshots

# 1. All Methods in Postman
![All Methods](ss/postman-all methods.png)

# 2. POST request in Postman
![Post Request](ss/postman-post.png)

# 3. Update Request in Postman
![Update Request](ss/postman-update.png)

* Author

 Gourav
 I built this project while learning Spring Boot. 🚀
 