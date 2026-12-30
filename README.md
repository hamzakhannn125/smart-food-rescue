# Smart Food Rescue – Karachi

A front-end showcase prototype for the Smart Food Rescue Platform. The public-facing website uses the name **Smart Food Rescue** (no “What If?” branding).

## Run locally
1. Extract the project folder.
2. Open it in Visual Studio Code.
3. Run `index.html` with the Live Server extension, or open it directly in a browser.

## Showcase features
- Karachi sample food listings across meals, bakery, desserts and cafe categories.
- Food photos, original prices and an automatically calculated exact 50% discounted price.
- Search, category filters and price sorting.
- Add to cart, quantity controls, remove item and checkout.
- Order Now checkout for a single item.
- Customer registration/login and order history (demo only).
- Restaurant/cafe/bakery registration with a Pending Approval state.
- Approved vendor demo dashboard for adding food listings and viewing orders.
- Daily order window from 12:00 AM to 4:00 AM.
- “Preview live deals” enables showcase ordering outside the real deal window.

## Owner approval demo
The platform owner can open the private owner dashboard with **Ctrl + Shift + A** while the website is open. New food-business registrations appear as Pending Approval and can be approved there. This shortcut is only for this local showcase.

## Important project limitation
This is a browser-only front-end demonstration. Data is saved in the current browser's localStorage. It does not provide secure real accounts, shared multi-device data, payment processing, or production-grade owner access. For the final deployed project, connect the approved proposal's PHP backend and MySQL database, add server-side authentication and role permissions, and keep the owner/admin route protected on the server. The browser shortcut is not secure and must not be used for a real production admin account.

## Deal rules represented
- Food listings must be uploaded before the daily deal window.
- Discount is exactly 50% (discounted price = original price / 2).
- Customer ordering is available from 12:00 AM to 4:00 AM.
