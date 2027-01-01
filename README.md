# Expense tracker (MERN)

A MERN app to record and review income and expenses.

## Features

- Sign-up with profile photo, and sign-in
- Add, edit, list and delete transactions
- API and database tests run in GitHub Actions

## Built with

React, Node.js, Express, MongoDB, Mongoose, Multer

## Run locally

```sh
npm ci
npm install --prefix client
MONGODB_URI=mongodb://127.0.0.1:27017/expenses npm run dev
```

The API runs on port 5000. Run the tests with `npm test`.

## Notes

- The client uses an older Create React App. On Node 17 or later, set `NODE_OPTIONS=--openssl-legacy-provider` if the build reports an OpenSSL error.
