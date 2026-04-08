# Fullstack Movies App

## Overview

A full-stack web application built with Node.js, Express, MongoDB, and React. The application allows users to sign up, authenticate, and perform CRUD operations on movie data through a secure REST API protected with JWT authentication.

## Tech Stack

* Node.js
* Express.js
* MongoDB (Mongoose)
* React
* JSON Web Token (JWT)
* Postman
* Render (deployment)

## Features

* User authentication (signup & signin)
* JWT-secured API endpoints
* Full CRUD operations for movies
* MongoDB collections for users and movies
* Input validation and error handling
* Frontend React application integrated with API
* Deployed backend and frontend

## Architecture

* Backend: REST API built with Express and MongoDB
* Frontend: React single-page application
* Authentication: JWT-based authentication for all protected routes

## API Endpoints

### Auth

* POST /signup → Register user
* POST /signin → Authenticate user and return JWT

### Movies

* GET /movies → Retrieve all movies
* GET /movies/:title → Retrieve a specific movie
* POST /movies → Add a movie
* PUT /movies/:title → Update a movie (requires JWT)
* DELETE /movies/:title → Delete a movie (requires JWT)

## Live Demo

### Frontend
https://csc3916-react19-0q1u.onrender.com


### Backend API
https://csc3916-assignment3-yevn.onrender.com

## Example Request

POST /signin

{
"username": "testuser",
"password": "password"
}

## Example Response

{
"token": "your_jwt_token_here"
}

## Testing

Postman collection includes:

* Authentication flow (signup → signin → token usage)
* CRUD operations testing
* Error case validation
* Response validation

## Future Improvements

* Add password hashing (bcrypt)
* Add role-based authorization
* Improve UI/UX
* Add search and filtering features


[<img src="https://run.pstmn.io/button.svg" alt="Run In Postman" style="width: 128px; height: 32px;">](https://app.getpostman.com/run-collection/51996823-b945f7dd-5bdc-4c73-aa5d-06cc4f370282?action=collection%2Ffork&source=rip_markdown&collection-url=entityId%3D51996823-b945f7dd-5bdc-4c73-aa5d-06cc4f370282%26entityType%3Dcollection%26workspaceId%3D25275803-dfa1-4ff4-9f9e-540eec3c38dd#?env%5BJoshiHW3%5D=W3sia2V5IjoidG9rZW4iLCJ2YWx1ZSI6IiIsImVuYWJsZWQiOnRydWUsInR5cGUiOiJkZWZhdWx0Iiwic2Vzc2lvblZhbHVlIjoiSldULi4uIiwiY29tcGxldGVTZXNzaW9uVmFsdWUiOiJKV1QgZXlKaGJHY2lPaUpJVXpJMU5pSXNJblI1Y0NJNklrcFhWQ0o5LmV5SnBaQ0k2SWpZNVl6WmpNRGxrTlRSbE1HWmtaREJtTXprMVlqSTBOQ0lzSW5WelpYSnVZVzFsSWpvaWRHVnpkSFZ6WlhJeE1qTWlMQ0pwWVhRaU9qRTNOelEyTlRZeE1URXNJbVY0Y0NJNk1UYzNORGMwTWpVeE1YMC5IbEJLc01xVlI5d2hYQUVxV21pV1pERkpjaVA3TTM2YW9GVFdsckV1Tk4wIiwic2Vzc2lvbkluZGV4IjowfV0=)


