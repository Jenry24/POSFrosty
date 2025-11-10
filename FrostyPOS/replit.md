# Frosty POS - Point of Sale System

## Overview
Frosty POS is a web-based Point of Sale system designed for an ice cream shop. It's a Progressive Web App (PWA) that provides a complete ordering, checkout, and sales tracking system.

## Tech Stack
- **Frontend**: Pure HTML5, CSS3, and JavaScript (no frameworks)
- **Data Storage**: Browser LocalStorage
- **Server**: Python HTTP server for static file serving
- **PWA**: Installable as a mobile/tablet app with offline support

## Project Structure
```
.
├── index.html           # Login page (default username: admin, password: 1234)
├── FROSTY.html         # Main menu page with product catalog
├── summary.html        # Order checkout and payment processing
├── sales.html          # Sales records with export functionality
├── addproduct.html     # Product management (add/edit/delete)
├── menu.js             # Core menu and cart logic
├── styles.css          # Main stylesheet
├── manifest.json       # PWA manifest
├── server.py           # Python static file server
├── frosty.jpg          # Logo image
└── icons/              # PWA icons and splash screens
```

## Features
1. **User Authentication**: Simple login system with admin credentials
2. **Product Catalog**: Organized into categories (Kiddie Edition, Sundaes, Floats, Premium)
3. **Order Management**: Add items to cart, adjust quantities, select sizes
4. **Checkout**: Support for Cash and GCash payment methods with change calculation
5. **Sales Tracking**: Record and view all completed transactions
6. **Sales Export**: Export sales data to Excel (daily, weekly, monthly)
7. **Product Management**: Add, edit, and delete products with image support
8. **PWA Support**: Installable on mobile devices for offline use

## Default Login Credentials
- Username: `admin`
- Password: `1234`

## Running the Application
The application is served on port 5000 using a Python HTTP server.

```bash
python3 server.py
```

The server includes cache-control headers to ensure updates are immediately visible.

## Data Persistence
All data is stored in browser LocalStorage:
- `posUser`: User credentials
- `frostyOrder`: Current cart/order items
- `frostySales`: Completed sales records
- `products`: Custom products added by users

## Recent Changes
- **2025-11-10**: Added Custom Category Management
  - Added ability to create custom ice cream categories in Add Product section
  - Category badges display (default categories in blue, custom in light blue)
  - Custom categories can be deleted (default categories are protected)
  - Menu page dynamically renders all categories (default + custom)
  - Categories stored in localStorage under 'customCategories' key
  - Section dropdown in product form now dynamically populated
  
- **2025-11-10**: Initial Replit setup
  - Created Python static file server with cache control and SO_REUSEADDR
  - Fixed manifest.json start_url to point to index.html
  - Configured workflow for port 5000
  - Added .gitignore for Python project
  - Fixed login.html references (changed to index.html)
  - Added Clear Order functionality to menu page

## Architecture Notes
- This is a client-side only application with no backend API
- All business logic runs in the browser
- Data persists only in browser storage (cleared on logout except sales)
- The logout function preserves sales data while clearing user session

## User Preferences
None documented yet.
