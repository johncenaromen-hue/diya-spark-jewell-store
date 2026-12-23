# Diya Spark Jewell Store

A mobile-friendly static storefront with product cards, a cart, and WhatsApp order submission. Cash on Delivery is the only payment choice; no online payment gateway is connected.

## Deploy on Vercel

1. Upload all files and the `assets` folder in this repository (keep `index.html` at the repository root).
2. In Vercel, choose **Add New → Project**, import `johncenaromen-hue/diya-spark-jewell-store` from GitHub.
3. Framework preset: **Other**. Build command: leave blank. Output directory: `.` (or leave the default if Vercel detects the static site).
4. Click **Deploy**. Vercel will provide a public `*.vercel.app` URL.

## Before taking real orders

- Confirm product photos, available sizes, stock, delivery charges, return/refund terms, and whether the complimentary gift offer applies.
- The displayed prices and WhatsApp/Instagram details are taken from the supplied promotional poster.
- Orders are sent to WhatsApp; the customer must receive a reply from the shop to confirm the order. There is no database, inventory sync, admin dashboard, or online payment processing in this static version.
