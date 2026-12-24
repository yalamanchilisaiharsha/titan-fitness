# Titan Fitness demo website

A responsive React + Vite frontend prepared as the first step of the Titan Fitness website. It includes example program sections, membership information, a trial request form marked as a demo, and WhatsApp chat links controlled from one business settings file.

## Open it locally

1. Open this folder in Antigravity.
2. Open Antigravity's terminal and run `npm run dev`.
3. Open the local URL printed in the terminal (usually `http://localhost:5173`).
4. To make a production bundle later, run `npm run build`.

## Set the gym's details

Edit `src/business.js`. Replace the sample location, phone, email, and opening hours with details approved by the gym owner. Set `whatsappNumber` to the international country code plus digits only, with no `+`, spaces, or punctuation. Until that is set, WhatsApp links lead to the contact section rather than a made-up number.

## Current limits

The trial form is a frontend demo. It does not send, store, or book anything. Do not collect real customer details with it. WhatsApp chat links work after a real number is configured. The hero photo and fonts are loaded from external services.

## Next stages

1. Confirm the owner's content, contact details, offers, and consent/privacy wording.
2. Add a booking API and database with server-side validation, spam protection, and access controls. Keep all secret keys on the server.
3. Add a private owner dashboard with authenticated access and minimal customer data exposure.
4. Configure and deploy the site, then hand over domain, hosting, credentials, and maintenance notes to the owner.

This demo is not production-ready for booking or customer data until those backend and privacy steps are complete.
