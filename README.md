## Auction System Running on Node Express (Typescript) and React (Typescript) - Backend and Frontend Setup

This repository contains the backend and frontend setup for the Auction System.


## Backend

The backend consists of a Docker configuration file (`docker-compose.yml`) and a migration script that needs to be run during the first-tim

### Step 1 - Start Postgres
docker compose up -d postgres

### Step 2- Install deps in the web container (mounted volume)
docker compose run --rm web npm install

### Step 3- Run the migration
docker compose run --rm web npm run migration:run

### Step 4- Start the web service
docker compose up -d web



### Built With
- (Node.js)[https://nodejs.org/]
- (Express)[https://expressjs.com/]
- (TypeScript)[https://www.typescriptlang.org/]
- (TypeORM)[https://typeorm.io/]
- (PostgreSQL)[https://www.postgresql.org/]

### Guide
You can find full guide for the backend setup in the [Backend Readme](./backend/readme.md)


## Frontend

The frontend is built using React and TypeScript. The `package.json` file contains the dependencies and scripts required for the frontend setup.

### Step 1 
Navigate to the frontend folder in the terminal

### Step 2
Run:
npm install
npm start

## Built With

- [React](https://reactjs.org/) - Front-end framework
- [TypeScript](https://www.typescriptlang.org/) - Typed JavaScript

### Guide
You can find full guide for the frontend setup in the [Frontend Readme](./frontend/README.md)

## Authors

- [HendryZheng](https://github.com/xen-HendryZheng)
