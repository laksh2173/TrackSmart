# TrackSmart - Time Tracking & Productivity Analytics System

## Overview

TrackSmart is a microservices-based Time Tracking and Productivity Analytics System developed using Java Spring Boot. The application helps users track daily activities, analyze productivity patterns, receive notifications, and generate reports for effective time management.

## Features

* User Registration and Login with JWT Authentication
* Secure API Gateway for centralized routing
* Time Log Management (Create, View, Update, Delete)
* Daily Analytics
* Weekly Analytics
* Category-wise Analytics
* Productivity Score Calculation
* Notification and Reminder Services
* Weekly Report Generation
* Service Discovery using Eureka Server
* Microservices Architecture

## Architecture

The system consists of the following microservices:

* User Service
* TimeLog Service
* Analytics Service
* Notification Service
* Report Service
* API Gateway
* Eureka Server
* UI Service

## Tech Stack

### Backend

* Java 17
* Spring Boot
* Spring Cloud Gateway
* Spring Data JPA
* Spring Security
* JWT Authentication
* Eureka Server
* REST APIs

### Database

* H2 Database

### Frontend

* Thymeleaf
* HTML
* CSS
* JavaScript

### Tools

* Maven
* Spring Tool Suite (STS)
* Git
* GitHub

## Project Workflow

1. User registers and logs into the system.
2. JWT token is generated for secure authentication.
3. Users create and manage time logs.
4. Analytics Service processes productivity insights.
5. Notification Service generates reminders and alerts.
6. Report Service creates weekly productivity reports.
7. API Gateway routes all requests securely between services.

## Key Benefits

* Improved time management
* Productivity monitoring
* Secure authentication
* Scalable microservices architecture
* Real-time analytics and reporting

## Installation

### Prerequisites

* Java JDK 17
* Maven
* Spring Tool Suite (STS)

### Run Order

1. Eureka Server
2. API Gateway
3. User Service
4. TimeLog Service
5. Analytics Service
6. Notification Service
7. Report Service
8. UI Service

Access the application at:

http://localhost:9090

## Screenshots

Add screenshots of:

<img width="939" height="639" alt="image" src="https://github.com/user-attachments/assets/67f39fd0-2b54-47eb-b077-0229b61de51d" />
<img width="939" height="424" alt="image" src="https://github.com/user-attachments/assets/0a4667e9-bc51-4d45-a258-217cec13277e" />


## Future Enhancements

* Email Notifications
* Mobile Application Support
* Cloud Deployment
* Advanced Analytics Dashboard
* Team Productivity Tracking

## Author

**Lakshmi Shree K P**

Java Full Stack Developer | Computer Science Engineering Student
