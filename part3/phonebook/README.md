# Phonebook API

This is the Express + MongoDB backend for the phonebook app.

The project also contains the production frontend build inside `build`, so the backend can serve the whole app in one place.

## Run locally

Create a `.env` file with:

```bash
MONGODB_URI=<YOUR-MONGODB-URI>
```

Then start the project:

```bash
npm install
npm run dev
```

App URL: http://localhost:3001