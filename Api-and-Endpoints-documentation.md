# API DOCUMENTATION <img src="https://keenethics.com/wp-content/uploads/2022/01/rest-api-1.svg" width="100" align="right">

Welcome to the API documentation for the *`Make Me Money`* project. This document provides a comprehensive guide to the API endpoints and how to interact with them. Please follow the guidelines below to make the most of this documentation.

![Docker Image](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20230630120346/What-is-REST-API.png)

## Base URL

The base URL for all API endpoints is http://localhost:3000 (or the URL you specified during installation).

## Authentication

This API requires user authentication via JSON Web Tokens (JWT). To access protected routes, include the JWT token in the Authorization header as follows:

```plaintext
Authorization: Bearer YOUR_JWT_TOKEN
```

## How to Use the API

To interact with the API, append endpoints to the base URL. Here are key examples:

- To access version 1 of the API: **`http://localhost:3000`**


### Example

For instance, assuming the base URL is [http://localhost:3000](http://localhost:3000), the process of accessing the user-related endpoint can be illustrated as follows:

- **Example**: **_`Base URL`/API/Endpoint**
- **Final URL**: **`http://localhost:3000/endpoint`**

**Note:** For a comprehensive list of available endpoints and their functionalities, please navigate to: _**[API ENDPOINTS](#api-endpoints)**_

## API Endpoints

**This structure simplifies navigation through the API and ensures clarity when constructing URLs for specific functionalities.**

> [http://localhost:5000/endpoint](http://localhost:5000)

You can seamlessly switch the example endpoint for various functionalities:

- To access Experiences: **`/experience`**
- To access Problemes: **`/probleme`**
- To access Projects: **`/project`**


**Note :** Explore further by switching the **`endpoint`** for different functionalities.

### Experiences

| Endpoint       | HTTP Method | Description         | Request Body                    | Response                 | Access Control           |
| -------------- | ----------- | ------------------- | ------------------------------- | ------------------------ | ------------------------ 
|`/experince`    | POST        | Add a new experinc  | experince object                | Newly created experince  | Private                   
|`/experince`    | GET         | Get all experince   | experince object                | All experience           | Public                   
|`/experince/:id`| DELETE      | Delete a experince  | experince ID                    | Confirmation of deletion | Authenticated users only 
|`/experince/:id`| update      | Get experince by ID | N/A                             | experince object         | Public                   

### Apartement

| Endpoint         | HTTP Method | Description         | Request Body                     | Response                 | Access Control |
| -----------------| ----------- | --------------------| -------------------------------- | ------------------------ | -------------- |
| `/probleme`      | GET         | Get all problem     | N/A                              | Array of all probleme    | Public         |
| `/probleme`      | POST        | Add a new problem   | probleme object                  | Newly created problem    | auth only      |
| `/probleme/:id`  | DELETE      | Delete a problem    | probleme ID                      | Confirmation of deletion | auth only      |
| `/probleme/:id`  | PUT         | update probleme ID  | N/A                              | probleme object          | Public         |

## Categories

| Endpoint          | HTTP Method | Description          | Request Body                        | Response                 | Access Control |
| ----------------- | ----------- | -------------------- | ----------------------------------- | ------------------------ | -------------- |
| `/project`        | GET         | Get all project      | N/A                                 | Array of all project     | Public         |
| `/project`        | POST        | Add a new project    | project object                      | Newly created project    | Manager only   |
| `/project:id`     | DELETE      | Delete a project     | project ID                          | Confirmation of deletion | Manager only   |
| `/project/:id`    | PUT         | Get a project by ID  | N/A                                 | project object           | Public         |

## Testing

- For testing purposes, you can use the provided test cases and use tools like Postman or cURL to interact with the API endpoints.