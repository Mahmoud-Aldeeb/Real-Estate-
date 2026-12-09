# Real Estate Application

A web application for browsing and searching properties, built with React. Properties come from local sample data in `src/data.js`.

Live demo: https://chipper-dieffenbachia-48ab08.netlify.app/

## Features

- Property listing display
- Detail page for each property
- Search by country, property type and price range
- Responsive interface
- Agent contact form on the details page

## Stack

React 18, React Router, React Context API, Tailwind CSS, Headless UI, React Icons, Create React App.

## Run it

```bash
npm install
npm start
```

The app opens at http://localhost:3000. Build with `npm run build`.

## What is inside

- `src/pages/`: Home and PropertyDetails
- `src/components/`: banner, search and dropdowns, house list and card, header, footer
- `src/components/HouseContext.js`: search state shared through context
- `src/data.js`: sample properties
