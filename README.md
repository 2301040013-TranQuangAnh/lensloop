# LensLoop v7 — Store UX and policies

Static GitHub Pages website. Replace repository root `index.html`; retain `IMAGE_SOURCES.md`.

## Changes
- Removes account UI and login gate; checkout collects recipient name, contact number, shipping address when delivery selected, creates order ID automatically and keeps history on same browser.
- Rental catalogue omits new/used condition; purchase catalogue groups new first and offers condition filter.
- Rental detail has standalone itemized quote (daily camera + daily accessories) × days + refundable deposit; shipping is added at checkout.
- Purchase detail offers clear condition, package, policies, qty and price summary.
- Expanded delivery, refundable deposit, ID-check-only, damage, returns and privacy policies.
- Single prominent student-project banner at page top. No payment integration.

## Test checklist
1. Open #/rent and #/buy. Confirm only buy shows condition and sorting/filter works.
2. Change rental dates, lens and accessories; quote changes; add to cart and ensure checkout total = goods + deposits + ship.
3. In checkout enter fictional recipient and telephone, choose delivery (address required) or pickup, place order, check generated order ID, receipt and #/orders.
4. Open policies and inspect deposit, ID, return and privacy terms.
5. Test on mobile with a narrow screen.

## Important limitations
This is a front-end student project: no authentication, server, identity verification, payment processing or fulfillment. Locally stored orders and prices do not represent actual transactions. Avoid collecting actual sensitive information. Shipping and policy parameters are suggested for a concept and require legal/operational confirmation before a real launch.
