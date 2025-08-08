# Diploma of Web Development at CoderAcademy - Cohort October 2024

## Assignment 1 - Containerise an Existing Application

### 15524 - Hernan Velasquez

# How to run the Travel Planner MERN app from your local machine

To start, make sure you have [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running. Then, from the folder ```TravelPlanner_Docker_Orchestration``` run in your terminal the following commands:

```
docker compose build
```

Next, from the root file, run:

```
docker compose up
```

Now, you can access the TravelPlanner App directly from your browser at http://localhost:5173, or by clicking the frontend port link directly from Docker Desktop.

To stop the application, run:

```
docker compose down
```

# Containerisation of the Travel Planner API

## Application Architecture of The Containerised App
The Travel Application is containerised using the MERN stack in a Docker Compose setup, comprising the following main components:

-  ***Frontend (React)***: this component is built and served through an **nginx** container in production. It handles user interaction and sends the requests to the backend.
   
-  ***Backend (Express.js)***: A Node.js Express server running in its own container, responsible for execution of all the user authentication, routing, and database interactions.
   
- ***Database (MongoDB)***: Hosted locally outside Docker, it is accessed via ```host.docker.internal```.
   
## Components Interaction

1. The Travel Planner application is loaded through the browser by using the port 5173, as ```htttp://localhost:5173``` which points to the **Nginx** container.
2. Nginx serves the React frontend using the file path ```/usr/share/nginx/html```
3.  Then the frontend exchange information with the backend through ```http://backend:3000``` —in the root file see ```frontend/.env```
4.  The backend handles API requests and interacts with the MongoDB database using Moongose.
5.  The data is retrieved or stored in MongoDB, and the response are sent back following the same channels.

## Application Architecture Diagram

![app-architecture-diagram](./resources/app-arch-diagram.drawio.png)

## Containerisation of the Travel Planner MERN Application

### Initial Setup
Create a new folder named ```TravelPlanner_Docker_Orchestration/```. Inside this folder, create two additional folders called ```frontend``` and ```backend```, where the repositories for the frontend and backend are stored, respectively.

Create another file named as ```docker-compose.yml```. In this file, drop the following:

```yml
services:
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
      tags:
        - travelplan-backend:prod
    image: travelplan-backend:prod
    ports: 
      - "3000:3000"
    env_file:
      - ./backend/.env
    environment:
      - NODE_ENV=production

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      tags:
        - travelplan-frontend:prod
    image: travelplan-frontend:prod
    ports:
      - "5173:80"
    env_file:
      - ./frontend/.env
    environment:
      - NODE_ENV=production
```

### Backend Setup
Create a file as ```backend/.env```, and inside this file copy the code below:

```
DATABASE_URL=mongodb://host.docker.internal:27017/travelplanner
PORT=3000
JWT_SECRET=(your-secret-variable-here)
NODE_ENV=development
```
- The ```DATABASE_URL``` will be used to connect to the MongoDB database. The portion ```host.docker.internal``` will refer to the host machine from within a Docker container.
- The ```JWT_SECRET``` defines a secret string to sign and verify JSON Web Tokens for authentication. This value is customizable during development — you can set it to anything you like. However, once the app is deployed, the end user will not be able to modify this variable.
- ```NODE_ENV``` can be set as 'development', 'testing' or 'production'. In this case, the container has been built for production but the 'development' environment returns verbose logs, which is useful during the building phase.


Next, in the root file of the ```backend``` folder, create a ```Dockerfile``` and drop the following:

```docker
# Stable Node image
FROM node:20

# Working directory inside the container
WORKDIR /app

# Copy package files 
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the entire backend project into the container
COPY . .

# Ready for Production environment
ENV NODE_ENV=production

# Expose the backend port
EXPOSE 3000

# Start the app 
CMD ["npm", "start"]
```

From this Dockerfile is worth to highlight:
- the ```WORKDIR /app``` defines the working directory inside the container to ```/app```, then all commands like 'COPY' and 'RUN' will be executed from this directory.
- ```COPY package*.json ./``` copies all dependencies needed for the adequate execution of the backend. 
- ```COPY . .``` copies the entire backend project from the host into the ```/app``` folder of the container.
- ```CMD ["npm", "start"]``` determines the command to run when starting the container.

Finally, as a secure practice, create a ```.dockignore``` file to avoid sharing sensitive information and to make the container lighter.

```
# Node modules
node_modules/

# Environment variables
.env

# Logs
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# OS-specific
.DS_Store

# Jest test cache
coverage/
.jest/
```

### Frontend Setup
Create a file as ```frontend.env```, and inside this file copy the code below:

```
VITE_API_URL=http://backend:3000
```

- With ```VITE_```, the prefixed variables are exposed to the frontend JavaScript code. In a production environment, ```backend``` refers to the Docker Compose service name, making the backend reachable from the frontend container.

Create a ```Dockerfile``` folder in the root folder of the frontend. Here, drop the following:

```docker
FROM node:20 AS builder

WORKDIR /app

COPY package*.json ./
RUN  npm install

COPY . .
RUN npm run build

FROM nginx:alpine

# Copy built app to Ngnix to serve the built app
COPY --from=builder /app/dist /usr/share/nginx/html

COPY nginx.conf /etc/nginx/conf.d/default.conf

# Expose port 80 for web access
EXPOSE 80
```
 - ```FROM nginx:alpine``` starts a minimal NGINX image to serve static files.
 - ```COPY --from=builder /app/dist /usr/share/nginx/html``` copies the distribution folder from the ```builder``` stage into the NGINX's default serving directory.

Create a file named ```nginx.conf``` inside the root of the frontend, and drop this code:

```
server {
    listen 80;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    error_page 404 /index.html;
}
```
This a standard *nginx* file, but the location ```try_files $uri $uri/ /index.html;``` is intended to check the requests, maps the real *uri* file, check if it is directory and if it does not exist, it falls back to ```/index.html```. This ensures the React Router handles the route instead NGINX.

To finalise the setup of the frontend, and similar to the backened, create a ```.dockignore``` to avoid sharing sensitive information and to make the container lighter.

```
node_modules
dist
.dockerignore
Dockerfile
.env
*.test.js
__tests__/
```