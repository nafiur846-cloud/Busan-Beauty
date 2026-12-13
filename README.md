# Busan Beauty - Free starter e-commerce website

This is a Google Apps Script + Google Sheets starter storefront.

## Included
- Daraz-inspired orange/white responsive storefront
- Product categories and search
- Cart and checkout form
- Cash on Delivery and manual bKash/Nagad/Rocket payment reference fields
- Google Sheets order storage
- Admin PIN login, order status updates, and add-product form

## Setup
1. Visit https://script.google.com/ and create a new project.
2. Replace the default `Code.gs` with the supplied `Code.gs`.
3. Click **+** > **HTML**, name it exactly `Index`, and paste `Index.html`.
4. Save the project.
5. Select `setupStore` in the function dropdown and click Run. Approve the Google permissions.
6. Open **Project Settings** > **Script Properties** > **Add script property**:
   - Property: `ADMIN_PIN`
   - Value: create a long, private PIN/password. Do not share it.
7. Deploy > **New deployment** > select **Web app**:
   - Execute as: **Me**
   - Who has access: **Anyone**
8. Deploy, authorize if asked, and open the Web app URL.

The spreadsheet named **Busan Beauty Store Data** is created in the Google account that runs setupStore. It contains `Products` and `Orders` tabs.

## Before accepting real orders
- Replace the demo product images and sample products.
- Replace the manual payment instructions in `Index.html` with your verified payment number and exact instructions.
- The payment fields only record a sender number and transaction ID; they do NOT automatically verify a payment.
- Test orders and delivery charges yourself before launch.
- Keep your admin PIN private. Anyone with the public storefront can place an order.
- This is a starter project, not a hardened marketplace. Add stronger admin authentication, spam protection, privacy/terms pages, backups, and a proper payment gateway before scaling.
- Google Apps Script and Sheets have quotas and are not intended for unlimited/high-volume commerce.
