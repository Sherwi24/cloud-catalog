
# Enterprise Cloud Service Catalog

## Project Description

This project is a Node.js web application developed using the Express framework. It provides an interface to explore cloud services and check system health through two JSON API endpoints.

## Technologies Used

- Node.js
- Express.js
- HTML
- CSS
- JavaScript
- Vercel
- GitHub

## API Endpoints

1. `/api/services` - Displays available cloud services.
2. `/api/status` - Displays system health information.

## Port Configuration: Local vs Production

Locally, this application uses port 8080 because process.env.PORT is usually not defined on a personal computer. The expression process.env.PORT || 8080 checks whether an environment-provided port exists; if not, it selects 8080. After starting the server, users can open http://localhost:8080 in a browser. In production, Vercel runs the Express application in its cloud platform and provides the port through the PORT environment variable when a port listener is used. The same code reads that assigned value automatically, rather than requiring a fixed port. This allows the application to work in both environments without changing the source code for each deployment.

## Developer

Name: Sherwin Jonathan.P

Roll Number: 2648054

