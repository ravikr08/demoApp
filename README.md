# Product App

A small Angular application for managing a product list. Add products with a name and price, optionally include a description and image, and remove entries from the list. Product records are stored in the browser's local storage.

## Live Demo

[Open the Product App](https://ravikr08.github.io/demoApp/)

## Features

- **Product form:** Add a product with a required name and price.
- **Optional details:** Include a description and an image.
- **Form validation:** Required fields are validated with Angular Reactive Forms.
- **Product list:** View saved products with their details and price.
- **Remove products:** Delete an item from the list.
- **Browser persistence:** Product data is stored in `localStorage`, so it remains available in the same browser.

## Tech Stack

- Angular 13
- TypeScript
- Angular Router
- Angular Reactive Forms
- HTML and CSS
- Browser Local Storage

## Run Locally

### Prerequisites

- Node.js and npm
- Angular CLI (optional; the project scripts invoke the local CLI)

Clone the repository and install dependencies:

```bash
git clone https://github.com/ravikr08/demoApp.git
cd demoApp
npm install
```

Start the development server:

```bash
npm start
```

Open [http://localhost:4200](http://localhost:4200).

## Available Commands

| Command | Description |
|---|---|
| `npm start` | Start the Angular development server |
| `npm run build` | Create a production build |
| `npm test` | Run unit tests with Karma |

## How Storage Works

The application saves product entries in the browser's local storage. This is a client-side demo: data is local to the browser and is not synchronized across devices or users. Clearing the browser's site data removes the saved entries.

## Repository

[View the source code](https://github.com/ravikr08/demoApp)
