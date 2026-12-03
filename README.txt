DEVOPSMART — COMPLETE READY-TO-RUN E-COMMERCE DEMO
=================================================

WHAT IS INCLUDED
- Responsive storefront with curated category filters, live search, sorting, product cards and product-specific image URLs.
- Persistent shopping cart (browser localStorage), quantity controls and stock-aware add-to-cart.
- Product microservice (port 5001) backed by MongoDB; seeds 20 products automatically on first startup.
- Order microservice (port 5002); validates and reserves stock, saves confirmed orders, and supports order history by customer email.
- Nginx frontend reverse proxy; browser calls same-origin /api routes.
- Docker Compose starts the complete stack and MongoDB with a persistent volume.

START THE COMPLETE SITE (NO CODE EDITS OR .ENV REQUIRED)
1. Extract this ZIP to a folder, e.g. Desktop\DevOpsMart_Complete.
2. Open Docker Desktop and wait until it says Docker is running.
3. Open PowerShell in the extracted DevOpsMart_Complete folder.
4. Run: docker compose up --build -d
5. Open: http://localhost:8080

USE THE SITE
- Browse/search/filter/sort products and add them to the cart.
- Checkout with name and email (phone/address are optional in this demo).
- On successful checkout, stock is atomically reserved by Product Service and the order is stored in MongoDB.
- The site refreshes product stock after checkout.
- Click Orders and enter the same email used at checkout to view saved orders.
- MongoDB data survives container restarts because of the mongo_data volume.

STOP / START
- Stop: docker compose down
- Start again: docker compose up -d
- To also erase the database and start fresh (DELETES orders and stock changes): docker compose down -v

SERVICES
- Storefront: http://localhost:8080
- Product Service health: http://localhost:8080/api/products (through Nginx)
- MongoDB: internal Docker network only

NOTES
- Product photos are individually mapped to Unsplash image assets. Internet access is needed for remote photos and Google Fonts.
- This is a portfolio/demo storefront with Cash on Delivery simulation. It does not process real payments or send real shipping notifications.
- For production deployment, add authentication, rate limiting, HTTPS, input validation policy, secrets management, payment gateway and order ownership controls.
- If port 8080 is already in use, change the left side of the frontend ports entry in docker-compose.yml (e.g. 8081:80). This is the only likely environment-specific adjustment.
\nIMAGE FIX UPDATE: Product photos are now bundled locally under frontend/assets. Product Service synchronizes image paths into existing MongoDB products on startup without resetting stock. Rebuild with: docker compose up --build -d. Then hard-refresh the browser with Ctrl+F5.\n