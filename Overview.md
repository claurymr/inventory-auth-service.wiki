# Inventory Service

> [!IMPORTANT]
> This solution is part of the Inventory Management System and should be run together with the rest of the services. The whole system is composed of the following components:
> - [API Gateway](https://github.com/claurymr/store-api) <--- Complete setup instructions can be found here.
> - [Inventory Auth Service](https://github.com/claurymr/inventory-auth-service) (this repository)
> - [Product Service](https://github.com/claurymr/product-service) 
> - [Inventory Service](https://github.com/claurymr/inventory-service) 

The service will be available at `http://localhost:5086` or `https://localhost:7078`.

## Overview
The Inventory Auth Service is responsible for managing authentication and authorization within the Inventory Management System. It ensures that only authorized users can access and perform actions on the system's resources. This service handles the generation and validation of JWT tokens, providing a secure mechanism for user authentication. It is designed to work seamlessly with other components of the system, such as the API Gateway, Product Service, and Inventory Service.

This solution uses Docker for containerization, making it easy to run on macOS, Linux, and Windows.