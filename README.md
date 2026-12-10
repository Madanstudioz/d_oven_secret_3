# D Oven Secret website

A responsive bakery portfolio + product catalogue + cart + printable order bill + WhatsApp checkout.

## Run locally
1. Install Node.js (LTS).
2. In this folder run `npm install`
3. Run `npm run dev`
4. Open the local URL shown in the terminal.

## Before publishing
- Open `src/data/products.js` and replace each `price: 0` with the client's confirmed INR price.
- Confirm WhatsApp number in `src/main.jsx` (`919123590806` is currently configured).
- Check product names, pack sizes, delivery fees and custom-order rules with the bakery owner.

## Deploy
Push this folder to a GitHub repository, then import that repository in Vercel.
Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`.

## Billing note
The generated bill is a customer order summary / pro-forma estimate, not a GST tax invoice or proof of payment. This version sends the order details to WhatsApp; it does not collect online payments or store orders in a server database.


## UPI checkout (manual verification)
- Customer checkout generates a UPI QR for the current cart total.
- UPI payee ID: `mathankumarr1998@oksbi` (configured at the owner's request).
- After paying, the customer enters the UPI transaction reference and sends the order invoice to WhatsApp.
- Payment is **not automatically verified** by this website. The bakery must verify the payment in its UPI/bank app before confirming the order.
- The QR is generated in the browser using the `qrcode.react` package; no external QR image service is used.


## Direct UPI app launch
- On supported mobile browsers, tapping **Proceed to payment** launches the installed UPI app chooser using a `upi://pay` intent.
- The intent includes the configured UPI ID and the exact cart total in INR.
- Android may show a chooser where the customer selects Google Pay or another installed UPI app. The website cannot force-open Google Pay specifically across all devices/browsers.
- If the UPI app does not launch (for example on desktop or unsupported browsers), the checkout page still provides a QR fallback.
- The phone number `7358590806` is not used as a payment address; the configured UPI ID `mathankumarr1998@oksbi` is used. Confirm the UPI ID is correct and active before accepting payments.
