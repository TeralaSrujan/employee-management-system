# Employee Management System

A server-rendered employee records application built with Express, MongoDB, Mongoose, and EJS.

## Features

- Create, search, edit, and delete employee records
- Server-rendered views with EJS
- Mongoose data modeling and MongoDB persistence
- Flash messages and method override support
- Basic analytics view and Bootstrap-based UI

## Run locally

Requirements: Node.js 16+, MongoDB, and a local database.

```bash
npm install
# create config.env with DATABASE_LOCAL and PORT
npm start
```

The repository currently contains the original prototype structure. Before public production use, add a start script, validate environment variables, use a generated session secret, apply authentication and authorization, validate request bodies, and add automated tests.

## Project status

This is a coursework prototype that demonstrates full-stack CRUD fundamentals. It should be treated as sample code rather than a production employee system.
