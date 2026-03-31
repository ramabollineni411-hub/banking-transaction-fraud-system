# banking-transaction-fraud-system
Developed a Banking Transaction &amp; Fraud Detection System using .NET Core and SQL Server, enabling secure fund transfers, transaction tracking, and fraud detection based on predefined rules. Implemented RESTful APIs, JWT-based authentication, and optimized database queries to ensure performance and reliability.

 Overview
The Banking Transaction & Fraud Detection System is a backend application built using .NET Core Web API. It simulates real-world banking operations such as account management, secure fund transfers, and fraud detection based on predefined rules.

 Features
User account creation and management  
Secure fund transfers between users  
Transaction history tracking  
Fraud detection based on threshold logic  
JWT-based authentication and authorization  
RESTful API design  
Error handling and validation  

  Tech Stack
Backend: .NET Core Web API  
Language: C#  
Database: SQL Server  
Authentication: JWT (JSON Web Token)  
API Testing: Swagger, Postman  
Version Control: Git, GitHub  

  Project Structure
  
banking-transaction-fraud-system/
│
├── backend/
│   └── Banking.API
│
├── database/
│   └── schema.sql
│
├── docs/
│   └── postman-collection.json
│
├── images/
│   ├── swagger.png
│   ├── postman.png
│   ├── database.png
│   └── architecture.png
│
└── README.md

Database Schema

Users Table
Id (Primary Key)  
Name  
Email  
Balance  

Transactions Table
Id (Primary Key)  
SenderId  
ReceiverId  
Amount  
CreatedAt  
IsFraud  

API Endpoints

User APIs
POST /api/users/create  
GET /api/users/{id}  

Transaction APIs
POST /api/transactions/transfer  
GET /api/transactions/history  

Fraud Detection Logic
Transactions above a threshold (e.g., $10,000) are flagged as fraud  
Can be extended with:
Frequent transactions in a short time  
Suspicious patterns  

Authentication
JWT-based authentication  
Secure endpoints require token  
Token generated during login  

Workflow

User registers or logs in  
System generates JWT token  
User initiates transaction  
System validates balance  
Fraud detection logic is applied  
Transaction is stored  
Response returned  

Testing
API testing using Swagger and Postman  
Unit testing can be done using NUnit/xUnit  

Future Enhancements
Machine learning-based fraud detection  
Microservices architecture  
Real-time alerts  
Cloud deployment (AWS/Azure)  

About:

Built by Rama Krishna Bollineni

GitHub: ramabollineni411-hub
