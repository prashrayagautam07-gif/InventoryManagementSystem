# GroceryFlow

GroceryFlow is a modern, decoupled web application for managing grocery inventory, logistics, and suppliers. It features a clean, responsive vanilla JavaScript frontend and a robust, secure PHP backend API.

## Features

- **Inventory Management**: Track and manage grocery products, quantities, and details.
- **Supplier Management**: A dedicated, full-featured module for adding, updating, and removing suppliers.
- **Logistics & Orders**: Create and manage logistics orders with high-fidelity UI components.
- **Secure Backend API**: Built with PHP and PDO prepared statements to prevent SQL injection and handle robust CRUD operations.
- **Decoupled Architecture**: Clear separation of concerns between the frontend (HTML/CSS/JS) and the backend (PHP API).
- **Centralized API Handling**: A single frontend wrapper (`api.js`) to handle all fetch requests and error checking consistently.
- **Role-Based Access**: Specialized functionality and authorization for Admin and Supervisor roles.

## Tech Stack

- **Frontend**: Vanilla HTML5, CSS3, JavaScript (ES6+)
- **Backend**: PHP 8+
- **Database**: MySQL / MariaDB (via PDO)

## Project Structure

```
InventoryManagement/
├── backend/
│   ├── api/            # API endpoints (e.g., suppliers.php, products.php)
│   ├── config/         # Database and helper configurations
│   └── controllers/    # Business logic (e.g., SupplierController.php)
├── frontend/
│   ├── components/     # Reusable UI HTML components
│   ├── css/            # Stylesheets (centralized utility classes)
│   ├── html/           # Pages (Dashboard, Suppliers, Products, etc.)
│   ├── images/         # Static assets
│   └── js/             # Client-side logic and centralized API caller
└── index.html          # Entry redirect page
```

## Getting Started

### Prerequisites

- A local development server like [XAMPP](https://www.apachefriends.org/index.html) (Apache & MySQL).
- PHP 8.0 or higher.

### Installation

1. **Clone the repository** into your XAMPP `htdocs` directory:
   ```bash
   cd c:\xampp\htdocs
   git clone <repository-url> InventoryManagement
   ```

2. **Database Setup**:
   - Start the MySQL service in XAMPP.
   - Create a new database for the application (e.g., `grocery_flow`).
   - Import the provided SQL schema (if applicable) to generate the required tables (e.g., `suppliers`, `products`, `users`).
   - Update `backend/config/db.php` with your local database credentials.

3. **Environment Setup**:
   - Verify `frontend/js/env.js` points to your local server (e.g., `window.env = { API_URL: 'http://localhost/InventoryManagement' };`).

4. **Run the Application**:
   - Start the Apache service in XAMPP.
   - Navigate to `http://localhost/InventoryManagement` in your web browser. You will be redirected to the login page.
