# API DOCUMENTATION <img src="https://keenethics.com/wp-content/uploads/2022/01/rest-api-1.svg" width="100" align="right">

# OverView

in the previous page we saw the backend API documentation now it's time to see the frontend API documentation

Welcome to the Frontend API documentation for the *`Make Me Money`* project. This document provides a comprehensive guide to the API endpoints and how to interact with them. Please follow the guidelines below to make the most of this documentation.

![Docker Image](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20230630120346/What-is-REST-API.png)

## Base URL

The base URL for all API endpoints is http://localhost:5173 (or the URL you specified during installation).


### Authentication

| Endpoint       | HTTP Method | Description         | Request Body                    | Response                 | Access Control           |
| -------------- | ----------- | ------------------- | ------------------------------- | ------------------------ | ------------------------ 
|`/Login`        | POST        | login to ur account | email and password              | token                    | Private                   
|`/register`     | POST        | create new account  | name email and password         | token                    | Public                   
|`/forgetPassword`| POST       | enter email         | email                           | check your email         | Authenticated only 
|`/resetPassword`| POST        | check email         | new password                    | password reset           | Public                   


## According to other endpoints of creating updating etc..., all exist in the profile to facilitate, all of themes are private routes


- For testing purposes, you can use the provided test cases and use tools like Postman or cURL to interact with the API endpoints.