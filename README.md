# Expense Tracker

A React demo for logging expenses with a title, amount, and date. Filter the list by year to see that year's monthly spending chart. The date picker and year filter are limited to 2019–2022. The app starts with sample entries; new expenses are kept only in memory and disappear on reload.

## Run locally

With Node.js and npm installed, run from the repository root:

```sh
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

If `npm start` fails with `ERR_OSSL_EVP_UNSUPPORTED` on Node.js with OpenSSL 3, the locked Webpack 4.44.2 needs the legacy provider. In a POSIX-compatible shell, retry with this temporary workaround for the start command only:

```sh
NODE_OPTIONS=--openssl-legacy-provider npm start
```
