# Books API Backend

[![Node.js](https://img.shields.io/badge/Node.js-14%2B-339933?logo=node.js)](https://nodejs.org/) [![Express](https://img.shields.io/badge/Express-4.19.2-lightgrey?logo=express)](https://expressjs.com/) [![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green?logo=mongodb)](https://mongodb.com/) [![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

Simple REST API for books data from MongoDB.
https://dataence-book-explorer-backend.vercel.app/

## Features

- Paginated book list, book details
- Search, filter, CORS
- Fast, minimal, easy to deploy

## Tech

- Node.js, Express, MongoDB

## Install & Run

```bash
npm install
npm start
```

## API

- `GET /api/books` - List books
- `GET /api/books/:id` - Book details

## Config

- .env for MongoDB URI, port

## Troubleshooting

- Check .env, MongoDB connection, port 3000

## Future

- More endpoints, auth, cloud deploy

## Dependencies

### Production

- `express`: Web framework
- `mongodb`: MongoDB driver
- `cors`: Cross-origin resource sharing
- `dotenv`: Environment variable loader

## Project Structure

```
backend/
├── server.js          # Main server file
├── package.json       # Dependencies and scripts
├── .env              # Environment variables (create from .env.example)
├── .env.example      # Environment template
└── README.md         # This file
```

## Error Handling

The API returns appropriate HTTP status codes:

- `200`: Success
- `404`: Book not found
- `500`: Server error

Error response format:

```json
{
  "success": false,
  "error": "Error message"
}
```

## CORS Configuration

The server is configured to accept requests from:

- `http://localhost:5173` (Vite dev server)
- `http://localhost:3000` (React dev server)

## Performance Notes

- Database connection uses connection pooling
- Queries are optimized with proper indexing
- Pagination prevents large data transfers
- Response data is kept minimal for faster loading
