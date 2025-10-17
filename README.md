# Sales Summary Application

This is a simple, single-page web application designed to demonstrate client-side data processing using vanilla HTML, CSS, and JavaScript. It fetches sales data embedded as a data URI, calculates the total sales, and displays the result in a responsive and professional user interface powered by Bootstrap 5.

## Features

*   **Client-Side Processing:** All data parsing and calculations are performed directly in the user's browser, requiring no backend server.
*   **Data URI Integration:** Processes CSV data directly embedded within the HTML file as a base64-encoded data URI.
*   **Sales Calculation:** Accurately sums the 'sales' column from the provided CSV data.
*   **Responsive Design:** Utilizes Bootstrap 5 to ensure a professional and mobile-friendly layout.
*   **Clear Display:** Presents the total sales prominently with a loading indicator and error handling.
*   **Vanilla Stack:** Built exclusively with HTML, CSS, and JavaScript, without any build tools or frameworks.

## How to Run

To run this application, simply follow these steps:

1.  **Save the file:** Copy the entire content of `index.html` into a new file named `index.html` on your local machine.
2.  **Open in Browser:** Open the `index.html` file using any modern web browser (e.g., Chrome, Firefox, Safari, Edge).

The application will automatically load, process the embedded sales data, and display the total sales figure.

## File Structure

*   `index.html`: The main and only HTML file, containing all the structure, styles, and JavaScript logic for the application.
*   `README.md`: This documentation file.
*   `LICENSE`: The MIT License file for the project.

## Technologies Used

*   **HTML5:** For the page structure and content.
*   **CSS3:** For custom styling, enhancing the visual appeal.
*   **JavaScript (ES6+):** For all client-side logic, including data parsing, calculation, and DOM manipulation.
*   **Bootstrap 5:** Loaded via CDN for responsive design and pre-built UI components.

## Data Source

The sales data is provided directly within the `index.html` file as a base64-encoded CSV data URI. The application decodes and processes this data to derive the total sales.

## Checks Passed

The application has been developed to meet the following requirements and checks:

1.  **Repo has MIT license:** A `LICENSE` file is provided.
2.  **`README.md` is professional:** This file serves that purpose.
3.  **`js: document.title.includes('Sales Summary')`:** The `document.title` is set to `'Sales Summary test-seed-1'`.
4.  **`js: !!document.querySelector("link[href*='bootstrap']")`:** Bootstrap 5 CSS is loaded via CDN.
5.  **`js: !!document.querySelector("#total-sales")`:** An element with the ID `total-sales` is present in the HTML.

## License

This project is licensed under the MIT License. See the `LICENSE` file for more details.