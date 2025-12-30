Project Overview

The Customer Management System is a RESTful web application developed using Spring Boot.
It allows users to perform CRUD (Create, Read, Update, Delete) operations on customer data such as name and address through well-defined REST APIs.

This project demonstrates core backend concepts including RESTful services, HTTP methods, request handling, and clean code structure.

.

🚀 Features

Add a new customer

Retrieve all customers

Update existing customer details

Delete a customer by ID

REST-based API design

JSON request and response handling

🛠️ Tech Stack

Java

Spring Boot

Spring Web (REST APIs)

Maven

Postman (for API testing)

IDE: IntelliJ IDEA / Eclipse
📂 Project Structure
src/main/java
 └── com.example.customermanagement
      ├── controller
      │    └── CustomerController.java
      ├── model
      │    └── Customer.java
      ├── service
      │    └── CustomerService.java
      └── CustomerManagementApplication.java

🔗 REST API Endpoints
1️⃣ Create Customer

POST /customers

Request Body (JSON):

{
  "name": "Rahul Kumar",
  "address": "Buxar, Bihar"
}


Response:

{
  "id": 1,
  "name": "Rahul Kumar",
  "address": "Buxar, Bihar"
}

2️⃣ Get All Customers

GET /customers

Response:

[
  {
    "id": 1,
    "name": "Rahul Kumar",
    "address": "Buxar, Bihar"
  }
]
