#  Budget Czar

A sleek, dark-mode expense tracker. I built this because I wanted a straightforward way to track my spending and see exactly where my money was going, without handing my data over to a third-party app.

 **Check out the Live Demo Here:([https://bebkilo-design.github.io/expense-track/])**

   Budget Czar Screenshot:([https://github.com/bebkilo-design/expense-track/issues/2#issue-6693395033])

### What it does
*   **Live Updates:** The dashboard instantly recalculates your total balance, income, and expenses every time you add or remove a transaction.
*   **Visual Breakdown:** Uses Chart.js to render a doughnut chart, so you can see a clear visual breakdown of your spending by category.
*   **Smart Forms:** The form is aware of what you're doing—switching between "Income" and "Expense" automatically updates the category dropdown to match.
*   **Safe & Saved:** I made sure to escape user input before rendering (to prevent XSS attacks), and your data stays safely in your browser via LocalStorage.
*   **Responsive:** Looks great on desktop and stacks perfectly on mobile.

### Built With
*   Vanilla JavaScript (ES6+)
*   HTML5 & CSS3 (Glassmorphism UI)
*   Chart.js
*   LocalStorage API

### Running it locally
Just clone the repo and open `index.html` in your browser. No build tools needed!
