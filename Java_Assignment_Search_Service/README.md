# Java Search Service Assignment

## Overview

This project demonstrates a microservice-based Search Service that
retrieves product information from an external Inventory Service through
REST APIs.

The Search Service processes the retrieved data using the Java Stream
API, filters products that are priced below \$50, and returns a sorted
list of product names.

The application follows a clean microservices architecture where each
service is designed with a single responsibility and communicates with
other services via HTTP-based APIs.

------------------------------------------------------------------------

## Microservices Architecture & Communication

The system consists of two independent Spring Boot microservices, each
responsible for a specific functionality.

### Communication Approach

-   **Type:** Synchronous Communication
-   **Protocol:** REST over HTTP
-   **Client Used:** Spring RestTemplate

The Search Service sends a synchronous HTTP request to the Inventory
Service to retrieve product data. It waits for the response before
processing the results.

This communication style is suitable for simple request--response
interactions and aligns well with the requirements of this assignment.

------------------------------------------------------------------------

## Tech Stack

-   Java 17
-   Spring Boot
-   Spring Data JPA
-   MySQL
-   REST APIs

------------------------------------------------------------------------

# Microservices

## 1. Inventory Service

-   Responsible for storing product data in a MySQL database
-   Provides REST APIs to retrieve product information

### Endpoints (Postman Testing)

#### Add Product

POST\
`localhost:8081/api/products`

Request Body (JSON):

``` json
{
  "name": "LAN Wire",
  "price": 50
}
```

You can add multiple products with prices both below and above 50.\
Do not include the ID because it will be automatically generated.

------------------------------------------------------------------------

#### Get All Products

GET\
`localhost:8081/api/products`

This endpoint retrieves all products stored in the MySQL database.

------------------------------------------------------------------------

## 2. Search Service

-   Consumes APIs provided by the Inventory Service
-   Uses synchronous REST communication through RestTemplate
-   Processes product data using the Java Stream API

### Internal Flow

1.  Calls the Inventory Service endpoint `/api/products`
2.  Filters products where price \< \$50
3.  Extracts only the product names
4.  Sorts the names alphabetically
5.  Returns the final list to the client

------------------------------------------------------------------------

### Endpoint (Postman Testing)

#### Get Products Under \$50

GET\
`localhost:8080/api/search/products-under-50`

Example Response:

``` json
[
  "LAN Wire",
  "USB Cable",
  "Wireless Mouse"
]
```

This endpoint returns only the names of products whose price is less
than \$50.

------------------------------------------------------------------------

# How to Run the Project

## 1. Configure MySQL

Start MySQL and create a database named:

`inventory_db`

In the `application.properties` file inside **inventory-service**,
update the MySQL username and password according to your system
credentials.

Before running the application for the first time:

Change:

`spring.jpa.hibernate.ddl-auto=update`

To:

`spring.jpa.hibernate.ddl-auto=create`

This will automatically create the product table inside the
`inventory_db` database.

After the table is created: 1. Stop the service 2. Change the
configuration back to:

`spring.jpa.hibernate.ddl-auto=update`

3.  Restart the service.

------------------------------------------------------------------------

## 2. Run Inventory Service

Navigate to the inventory-service directory:

``` bash
cd inventory-service
mvn spring-boot:run
```

The Inventory Service will start on **Port 8081**.

------------------------------------------------------------------------

## 3. Run Search Service

Navigate to the search-service directory:

``` bash
cd search-service
mvn spring-boot:run
```

The Search Service will start on **Port 8080**.

------------------------------------------------------------------------

# Author

**Bhav Bothare**\
MCA \| Java Full Stack Developer

Email: bhav9bothare@gmail.com\
LinkedIn: https://www.linkedin.com/in/bhav-bothare-07335229b/\
GitHub: https://github.com/Bhav-Snipet\
Mobile: 7020875435