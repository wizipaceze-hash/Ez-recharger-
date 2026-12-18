# EZ RECHARGE — prototype

This is a responsive front-end prototype for the EZ RECHARGE concept, using a blue interface with small red accents.

## Run it
- Extract the ZIP.
- Open `index.html` in a modern browser, or serve the folder with a local/static web server.
- For installable PWA behavior and service-worker caching, serve it over HTTPS or localhost.

## Included
- Customer home dashboard
- 1xBet recharge form and demo confirmation
- Airtel Money payment information screen
- Wallet placeholder
- Transaction history (demo requests only)
- Administrator dashboard preview
- Responsive mobile-first layout

## Important limitations
This is **not a live money-transfer or betting-recharge system**. It does not collect payments, hold real wallet funds, authenticate customers, or credit 1xBet accounts. Demo requests are held only in the current browser session.

## Needed before launch
1. Confirm business and regulatory requirements for payment collection and stored-value wallets in Gabon.
2. Obtain approved Airtel Money merchant/API access for Gabon.
3. Obtain an authorized 1xBet integration or commercial arrangement. Do not automate deposits through customer credentials or unofficial methods.
4. Build a secure backend, database, authentication, audit logs, payment callbacks/webhooks, idempotency, fraud controls, reconciliation, and admin permissions.
5. Deploy over HTTPS and complete provider sandbox and production testing.

Never ask customers for their Airtel Money PIN or OTP. Use the official provider authorization flow.
