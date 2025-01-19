## Features
- Login and authenticate

> The service will be available at `http://localhost:5086` or `https://localhost:7078`.

## API Endpoints

### Login

- **URL:** `/Login`
- **Method:** `POST`
- **Request:** 
    ```json
    {
        "username": "string",
        "password": "number",
    },
    ```
- **Response: 200 Ok**
    ```json
    {
        "token": "string",
        "error": "string"
    }
    ```