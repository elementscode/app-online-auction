![Online Auction: The lots page with the amount bid so far, the number of bids placed and a card for each lot with its photo and countdown.](.github/online-auction.png)

# Online Auction

An open source online auction for a charity or club, with lots with photos, live bidding, outbid and winner emails, and card payment. Use the online auction as it is, or ask an AI agent such as Claude Code for each change your organization needs.

**[Run the online auction on your machine](https://elements.dev/apps/online-auction)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Lots.** Bidders browse every lot as a card with a photo, a countdown and the current bid, and filter by lots closing today, lots they watch and closed lots.
- **Live bidding.** A bidder enters an amount of at least the current bid plus the increment. Everyone looking at the lot sees the new bid and the bid history change.
- **Closing extension.** A bid placed in the last two minutes of a lot adds two minutes to the close time.
- **Watch list.** A bidder watches a lot and gets an email when someone bids over them. A bidder who places a bid watches the lot automatically.
- **Winners and payment.** A job closes each lot at its close time and records the high bidder as the winner. The winner gets an email and pays by card through Stripe Checkout.
- **Results and new lots.** An admin sees the total raised, the amount collected and each lot's winner and payment status, and adds a lot with its photos.

## Elements

You continue building the online auction with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This online auction is built with these parts of Elements:

- **Live tables.** Lots, bids and watches update on every open lots page, lot page and results page when a bidder places a bid.
- **Sign-in and sessions.** Admin and bidder accounts. Only an admin opens the results page and adds a lot.
- **Jobs and cron.** A cron entry runs every minute to close lots that are past their close time. Jobs send the outbid and winner emails.
- **Email.** The outbid email to the previous high bidder and the winner email with a link to pay.
- **RPC functions.** The browser calls server functions directly to place a bid, sign in, sign up and add a lot.
- **File uploads.** An admin uploads photos when adding a lot, and the lot page serves them.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
