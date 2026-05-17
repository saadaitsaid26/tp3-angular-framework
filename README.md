# Angular Basics & Spring Boot REST API

![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-F2F4F9?style=for-the-badge&logo=spring-boot)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)

## 📖 Project Description
This repository serves as a foundational project demonstrating the integration between a modern frontend built with **Angular** and a robust backend REST API built with **Spring Boot**. The system effectively models a simple "Products" management application, illustrating best practices for client-server communication, component-based architecture in Angular, and MVC patterns in Spring Boot.

## 🚀 Technologies Used

### Frontend
- **Angular** (Standalone Components)
- **TypeScript**
- **HTML5 / CSS3**

### Backend
- **Java 17+**
- **Spring Boot 3.4.4**
- **Spring Web MVC**
- **Spring Data JPA**
- **Maven**

---

## 🏗️ Project Architecture & Structure

The repository is organized into two main modules to ensure a clean separation of concerns:

```
📦 TP-Angular
 ┣ 📂 product-frontend      # Angular Single Page Application
 ┃ ┣ 📂 src/app
 ┃ ┃ ┣ 📂 components        # Reusable UI components (Product List, Product Item)
 ┃ ┃ ┣ 📂 models            # TypeScript interfaces/types
 ┃ ┃ ┗ 📂 services          # Angular services for HTTP communication
 ┃ ┗ 📜 angular.json
 ┗ 📂 products-service      # Spring Boot REST API
   ┣ 📂 src/main/java
   ┃ ┗ 📂 net.youssfi.webmvcproducts
   ┃   ┣ 📂 entities        # JPA Entities (Product)
   ┃   ┣ 📂 repository      # Spring Data Repositories
   ┃   ┗ 📂 web             # REST Controllers & API endpoints
   ┗ 📜 pom.xml
```

---

## ⚙️ Installation Steps

### Prerequisites
- [Node.js](https://nodejs.org/) & NPM (for the Angular frontend)
- [Java JDK 17+](https://adoptium.net/) (for the Spring Boot backend)
- [Maven](https://maven.apache.org/) (optional, since a Maven wrapper `mvnw` is included)

### Backend Setup (`products-service`)
1. Navigate to the backend directory:
   ```bash
   cd products-service
   ```
2. Resolve dependencies and build the project:
   ```bash
   ./mvnw clean install
   ```

### Frontend Setup (`product-frontend`)
1. Navigate to the frontend directory:
   ```bash
   cd product-frontend
   ```
2. Install Node.js dependencies:
   ```bash
   npm install
   ```

---

## ▶️ Execution Steps

### 1. Start the Backend API
From the `products-service` directory, run the Spring Boot application:
```bash
./mvnw spring-boot:run
```
*The backend API will start on `http://localhost:8080`.*

### 2. Start the Frontend Application
From the `product-frontend` directory, start the Angular development server:
```bash
ng serve
```
*The application will compile and become accessible at `http://localhost:4200`.*

---

## 📸 Screenshots

![Home](screenshots/home.png)
![Dashboard](screenshots/item.png)

---

## 👤 Author

**Name:** Saad AIT SAIDOU-ALI
**Email:** saadaitsaidouali@gmail.com
