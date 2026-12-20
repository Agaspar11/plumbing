# Hexa Plumbing & Gas — website

Single-page website for Hexa Plumbing & Gas Ltd (Greater Manchester) with an online booking system.

## Files

- `index.html` — the whole site: markup, styles and scripts
- `images/` — photos used by the site

No build step. Open `index.html` in a browser, or upload `index.html` and the `images` folder together to any static host (GitHub Pages, Netlify, Vercel, cPanel).

## Sections

Header with services menu · hero slider · about · services · areas covered (with postcode checker) · online booking · blog · FAQ · footer with newsletter.

## Booking system

Four steps: service → date and two-hour arrival window → customer details → confirm. Sundays, past times and already-booked slots are blocked, and postcodes outside the coverage area get a warning.

Bookings and newsletter sign-ups are only stored in the visitor's own browser until a form service is connected. To send them to the business, set these constants near the top of the script in `index.html` to a form endpoint (for example Formspree or Web3Forms):

```js
const BOOKING_ENDPOINT = '';
const NEWSLETTER_ENDPOINT = '';
```

Each booking is sent as JSON with the reference, service, date, arrival window, name, phone, email, postcode, address, property type and notes.

## Before going live

- Replace the sample contact details: phone `0161 496 0732`, mobile `07700 900418`, the Ancoats address and `hello@hexaplumbingandgas.co.uk`. Search `index.html` for each one.
- Confirm the business claims shown on the site: Gas Safe registration, 12-month workmanship guarantee, £0 call-out on booked visits and response times.
- Connect the booking and newsletter endpoints above.

## Photo credits

Photos are from [Unsplash](https://unsplash.com) under the Unsplash License. Photographer credits are listed in the footer under "Photo credits".
