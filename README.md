# Docker Test App

A simple Node.js + Express application connected to MongoDB.\
This project demonstrates Dockerizing a Node.js application and using
Docker Compose to run MongoDB and Mongo Express.

## Technologies

-   Node.js
-   Express.js
-   MongoDB
-   Mongo Express
-   Docker
-   Docker Compose

## Project Structure

``` text
docker-testapp/
├── public/
├── Dockerfile
├── mongodb.yaml
├── package.json
├── package-lock.json
├── server.js
└── README.md
```

## Implementation

1.  Created a Node.js application using Express and MongoDB.
2.  Added a `Dockerfile` to create a Docker image for the Node.js
    application.
3.  Used Docker Compose to configure MongoDB and Mongo Express.
4.  Configured environment variables for MongoDB credentials.
5.  Used Docker volume mapping to persist MongoDB data.
6.  Configured port mapping for the application, MongoDB, and Mongo
    Express.
7.  Connected the services using the Docker Compose service name
    `mongo`.

## Application

The Node.js application runs on port `5050`.

MongoDB configuration:

-   Database: `vinny-db`
-   Collection: `employees`
-   Username: `admin`
-   Password: `qwerty`

### API Endpoints

**Get all users**

``` text
GET /getUsers
```

**Add a new user**

``` text
POST /addUser
```

Example request:

``` json
{
  "name": "Vinny",
  "age": 25
}
```

## Run Locally

Install dependencies:

``` cmd
npm install
```

Start the application:

``` cmd
node server.js
```

## Docker

Build the application image:

``` cmd
docker build -t docker-testapp:1.0 .
```

Run the container:

``` cmd
docker run -d -p 5050:5050 --name docker-testapp docker-testapp:1.0
```

## Docker Compose

Start MongoDB and Mongo Express:

``` cmd
docker compose -f mongodb.yaml up -d
```

Check services:

``` cmd
docker compose -f mongodb.yaml ps
```

Stop services:

``` cmd
docker compose -f mongodb.yaml down
```

### Access

-   **Node.js App:** `http://localhost:5050`
-   **MongoDB:** `localhost:27017`
-   **Mongo Express:** `http://localhost:8081`
