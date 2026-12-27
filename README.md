# Dynamic JavaScript DOM Logic & RESTful API Client

## Project Overview
This project demonstrates dynamic JavaScript DOM manipulation and REST API integration using the FakeStoreAPI.

It allows users to browse products, search by product name, filter by category, and sort products by price.

## Features
- Fetches product data using the Fetch API and async/await.
- Dynamically displays products using JavaScript DOM manipulation.
- Live product search.
- Category-based filtering.
- Price sorting (Low to High and High to Low).
- Saves the selected category preference using localStorage.
- Loading skeleton UI while products are loading.
- Error message handling when products cannot be fetched.
- Responsive layout for different screen sizes.

## Technologies Used
- HTML5
- CSS3
- JavaScript (ES6+)
- Fetch API
- FakeStoreAPI
- localStorage

## Project Structure
```text
dynamic-javascript-api-client/
│
├── index.html
├── styles.css
├── api.js
├── app.js
├── script.js
├── reports.html
├── settings.html
├── README.md
│
└── screenshots/
    ├── 320 responsive.png
    ├── 768 responsive.png
    ├── 1024 responsive.png
    └── 1440 responsive.png
```

## API Used
FakeStoreAPI: https://fakestoreapi.com/products

## How to Run
1. Clone or download this repository.
2. Open the project folder in VS Code.
3. Open `index.html` using Live Server.
4. Explore the product search, category filter, and sorting features.

## JavaScript Modules
- **api.js:** Handles API requests and retrieves product data.
- **app.js:** Handles product rendering, search, filtering, sorting, loading UI, and localStorage.
- **script.js:** Handles the existing dashboard modal functionality.

## Responsive Testing
The project includes responsive screenshots for:
- 320px – Mobile
- 768px – Tablet
- 1024px – Laptop
- 1440px – Desktop

## Author
GitHub: https://github.com/rowdygurll
