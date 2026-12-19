# Cart

A storefront with a product catalog, product pages and a full cart flow, built with **React, Redux and GraphQL**. The frontend talks to a small **Apollo Server** backend written in TypeScript.

## Features

### Product listing

Products are grouped by category, with out-of-stock items marked.

<p align="center">
    <img src="./src/assets/snapshots/plp-1.png" width="70%" />
    <img src="./src/assets/snapshots/plp-2.png" width="70%" />
</p>

### Product page

Image gallery, description, price and selectable attributes such as size and color.

<p align="center">
    <img src="./src/assets/snapshots/pdp-1.png" width="70%" />
    <img src="./src/assets/snapshots/pdp-2.png" width="70%" />
</p>

### Cart and minicart

Change quantities, review selected attributes and see the running total, either on the cart page or in the overlay that opens from the navbar.

<p align="center">
    <img src="./src/assets/snapshots/cart.png" width="70%" />
    <img src="./src/assets/snapshots/minicart.png" width="50%" />
</p>

### Currency switcher

Every price in the app follows the currency picked in the navbar.

<p align="center">
    <img src="./src/assets/snapshots/conversion.png" width="70%" />
</p>

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 16, Redux, React Router 5 |
| Data | GraphQL with Apollo Client (`apollo-boost`, `react-apollo`) |
| Backend | Apollo Server 2, TypeScript |

## Project structure

```
src/
├── components/   navbar, cart, currencies, loader
├── modules/      products (listing), product (details), minicart, checkout, notFound
├── resources/    Redux actions and reducers, GraphQL queries, shared helpers
└── server/       Apollo Server: schema, resolvers and product data
```

## Getting started

Clone the repository:

```bash
git clone https://github.com/NemanjaDobranic/cart.git
cd cart
```

Start the GraphQL server on `http://localhost:4000`:

```bash
cd src/server
npm install
npm run build
npm start
```

In a second terminal, start the frontend on `http://localhost:3000` from the repository root:

```bash
npm install
npm start
```

## License

This project is licensed under the [MIT License](https://opensource.org/license/mit/).
