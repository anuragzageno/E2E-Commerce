# eKart - E-commerce Backend

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=ved-asole_eKart-ecommerce-backend&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=ved-asole_eKart-ecommerce-backend)
[![Maven Checks](https://github.com/ved-asole/eKart-ecommerce-backend/actions/workflows/maven-checks.yml/badge.svg)](https://github.com/ved-asole/eKart-ecommerce-backend/actions/workflows/maven-checks.yml)
[![Better Stack Badge](https://uptime.betterstack.com/status-badges/v1/monitor/1h7k6.svg)](https://coders-arena.betteruptime.com)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=ved-asole_eKart-ecommerce-backend&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=ved-asole_eKart-ecommerce-backend)

This repository contains the backend source code for eKart, a feature-rich e-commerce platform. The application is built with Java and the Spring Boot framework, providing a robust and scalable foundation for online shopping functionalities.

## 📚 Table of Contents

- [About The Project](#about-the-project)
- [Features](#features)
- [Screenshots](#screenshots)
- [ER Diagram](#er-diagram)
- [Built With](#built-with)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [API Documentation](#api-documentation)
- [Database](#database)
- [Testing](#testing)
- [Configuration Profiles](#configuration-profiles)
- [License](#license)

## About The Project

eKart is a comprehensive e-commerce backend designed to power an online store. It provides all the necessary APIs for managing products, users, orders, and payments. The project follows best practices for REST API development and includes features like authentication, authorization, and caching.

This backend is designed to be used with a separate frontend application, which is responsible for the user interface.

## Features

*   **User Authentication**: Secure user registration and login with JWT.
*   **Product Management**: APIs for creating, reading, updating, and deleting products.
*   **Shopping Cart**: Functionality for adding, viewing, and managing items in a shopping cart.
*   **Order Processing**: End-to-end order management, from creation to completion.
*   **Payment Integration**: Integrated with Stripe for secure payment processing.
*   **Admin Dashboard**: A dedicated interface for administrators to manage the platform.
*   **Caching**: Utilizes Redis for caching to improve performance.
*   **API Documentation**: Interactive API documentation with Swagger.

## Screenshots

### 1) Home Page 🏠
![Home Page](eKart_shopping_home.png)

### 2) All Products 🛍️
![All Products](eKart_shopping_all-products.png)

### 3) Cart 🛒
![Shopping Cart](eKart_shopping_cart.png)

### 4) Orders 📦
![Orders](eKart_shopping_orders.png)

### 5) Admin Dashboard 📊
![Admin Panel](eKart_shopping_admin-panel.png)

### 6) Payment Gateway 💳
![Payment Gateway](eKart_shopping_payment-gateway.png)

## ER Diagram

![Ekart Shopping ER Diagram](ekartdb-backend-ER-diagram.png)

## Built With

This project is built with the following technologies:

*   [Java 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
*   [Spring Boot 2.7.18](https://spring.io/projects/spring-boot)
*   [Spring Web](https://docs.spring.io/spring-framework/docs/current/reference/html/web.html)
*   [Spring Data JPA](https://spring.io/projects/spring-data-jpa)
*   [Spring Security](https://spring.io/projects/spring-security)
*   [Maven](https://maven.apache.org/)
*   [PostgreSQL](https://www.postgresql.org/)
*   [H2 Database](https://www.h2database.com/html/main.html) (for testing)
*   [Redis](https://redis.io/) (for caching)
*   [Stripe](https://stripe.com/) (for payments)
*   [Swagger](https://swagger.io/) (for API documentation)
*   [Lombok](https://projectlombok.org/)
*   [ModelMapper](http://modelmapper.org/)
*   [JWT](https://jwt.io/)

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

*   **Java 17**: Make sure you have JDK 17 installed.
*   **Maven**: Make sure you have Maven installed.
*   **PostgreSQL**: The application uses PostgreSQL as its primary database.
*   **Redis**: The application uses Redis for caching.

### Installation

1.  **Clone the repository**
    ```sh
    git clone https://github.com/ved-asole/eKart-ecommerce-backend.git
    cd eKart-ecommerce-backend
    ```

2.  **Install dependencies**
    ```sh
    mvn install
    ```

3.  **Configure environment variables**

    The application requires the following environment variables to be set. You can set them in your operating system or create a `.env` file.

    *   `jsonSecretKey`: A secret key for JWT generation (e.g., `your-secret-key`).
    *   `adminPassword`: The password for the default admin user (e.g., `your-admin-password`).
    *   `stripeEndpointSecret`: Your Stripe endpoint secret key.
    *   `emailUsername`: Your Gmail username for sending emails.
    *   `emailPassword`: Your Gmail password or app password.

4.  **Run the application**
    ```sh
    mvn spring-boot:run
    ```
    The application will be available at `http://localhost:8000`.

## API Documentation

The API documentation is generated using Swagger and is available at:

[http://localhost:8000/swagger-ui/](http://localhost:8000/swagger-ui/)

## Database

The application uses PostgreSQL as its primary database. The database schema is managed by Spring Data JPA (Hibernate). When the application starts, it will automatically create the necessary tables based on the entity classes.

The ER diagram above provides an overview of the database schema.

## Testing

To run the automated tests, use the following Maven command:

```sh
mvn test
```

## Configuration Profiles

The application uses Spring Profiles to manage different configurations. The available profiles are:

*   `dev`: For development environment. Uses H2 in-memory database.
*   `prod`: For production environment. Uses PostgreSQL database. (Default)
*   `docker`: For running the application in a Docker container.
*   `uat`: For user acceptance testing.

To run the application with a specific profile, you can use the `-Dspring.profiles.active` flag:

```sh
mvn spring-boot:run -Dspring.profiles.active=dev
```

## License

Distributed under the Apache-2.0 License. See `LICENSE` for more information.
