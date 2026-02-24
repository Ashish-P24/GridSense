GridSense
Smart Energy Monitoring & Smart Grid Management System

GridSense is a full-stack web-based platform designed to monitor energy consumption, analyze usage patterns, and simulate intelligent smart grid management.

The system provides real-time dashboards, anomaly detection, peak load monitoring, and demand forecasting — all implemented entirely in software with zero hardware dependency.

📌 Project Overview

GridSense enables:

Real-time energy consumption monitoring

Historical data analysis

Peak load detection

Abnormal usage alerts

Demand forecasting using moving average

Optimization recommendations for load balancing

The system simulates smart meters and provides role-based dashboards for consumers, grid operators, and administrators.

🏗 System Architecture
Smart Meter Simulator (@Scheduled - Spring Boot)
                ↓
         Spring Boot Backend (REST API)
                ↓
           PostgreSQL Database
                ↓
             React Frontend

Everything is software-driven.
No physical hardware or IoT devices are required.

🛠 Tech Stack
Backend

Java 17

Spring Boot

Spring Security (JWT Authentication)

Spring Data JPA

Lombok

Maven

Database

PostgreSQL (Local)

pgAdmin

Frontend

React

React Router

Axios

Recharts

Context API

Tools

IntelliJ / VS Code

Postman

Git & GitHub

👥 User Roles
1. Consumer

View personal energy usage

Monitor daily & monthly consumption

Receive abnormal usage alerts

View estimated bills

2. Grid Operator

View aggregated grid load

Monitor peak usage trends

Analyze system-wide consumption

3. System Administrator

Manage users and configurations

Monitor system health

Access full grid statistics

⚙ Core Features
🔹 Real-Time Monitoring

Energy readings generated every 5 seconds

Automatic dashboard refresh

Time-series data storage

🔹 Smart Grid Intelligence

Total grid load aggregation

Peak detection logic

Abnormal usage detection

Forecasting using moving average

🔹 Alerts & Notifications

Peak load warnings

High consumption alerts

Recommendation suggestions

🔹 Role-Based Access Control

JWT authentication

Secure API endpoints

Data isolation per user

🗄 Database Design
Main Tables

users

roles

meters

energy_readings

alerts

The system uses relational mapping via JPA with proper entity relationships.

🔐 Security

JWT-based authentication

Password encryption (BCrypt)

Role-based authorization

Secure REST APIs

📊 Smart Grid Logic
Peak Detection

If total grid load exceeds threshold:

totalLoad > MAX_CAPACITY → Trigger Peak Alert
Abnormal Usage Detection

If user consumption exceeds historical average by threshold percentage:

currentUsage > 150% of average → Generate Alert
Forecasting

Demand forecasting is implemented using a 7-day moving average.

🚀 How to Run the Project
Backend

Install PostgreSQL locally

Create database: gridsense

Configure application.properties

Run Spring Boot application

mvn spring-boot:run
Frontend
npm install
npm start

Frontend runs on:

http://localhost:3000

Backend runs on:

http://localhost:8080
🎯 Project Objectives

Demonstrate full-stack development capability

Implement real-time data processing

Apply smart grid analytics concepts

Enforce secure, role-based system design

Deliver a scalable and maintainable architecture

📚 Academic Context

This project is developed as part of a Software Engineering Lab submission and follows IEEE SRS standards for requirement specification and system design.

🔮 Future Enhancements

Renewable energy integration

Advanced forecasting algorithms

Real-time WebSocket updates

Cloud deployment

Mobile-friendly UI

👨‍💻 Contributors

Ashish Pathak

Team Members

📄 License

This project is developed for academic purposes.
