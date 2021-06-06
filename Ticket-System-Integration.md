As of the summer of 2021, we have 3 differnent ticketing/payment systems:

* Brown Paper Tickets (BPT) - has been used to handle both bidding (act/vendor) and purchase of all show & conference tickets.  This was our 1 and only payment/ticket system until 2020.
* PayPal - currently in place only for bidding - if a user has not already purchased an act or vendor fee, they are routed through PayPal to pay for their bid.  The GBE system itself, manages the nature of the fee in terms of donation vs. fixed price, and any add on options.  Paypal is purely the payment system - it takes money and puts in the conference's paypal account.  What a ticket should cost and what it grants is all within the GBE system.  At this time, Paypal integration is NOT capable of handing ticket purchase for conference or show attendance.
* Eventbrite (EB) - is configured for ticket payments as of 2021.  Eventbrite is an analog to BPT, and could be used for both bidding and ticketing - but given that paypal has already been configured for bids, this system is currently being developed for ticketing of shows and conference events

# Common Attributes:

For all 3 systems, what the user is paying for and what that gives them in the site can be managed and viewed at Special -> Manage -> Tickets and Special -> Manage -> Ticket Transactions.  All tickets will be shown on the former (regardless of payment method) and all purchases will be shown on the latter.  The "Sync with Ticketing Site", however, will only sync with BPT & EB - technically, Paypal is NOT a ticketing site, in terms of how we use it.  It is, in fact, sending us push notifications, so syncing isn't really thing we do ("sync" implies initiating a pull of data, in Paypal's case, the data is pushed via a webhook).

Under the covers, all 3 use the same data stores, so, technically, it is possible to switch between systems DURING a conference and have old purchases originating form a previous payment system be respected by the current configuration.  That's currently true in terms of Bids in GBE2021 - old bids and payments from BPT are respected although Paypal is used for current bigs and payments

# Setup

## Setting up Eventbrite:

All of the Eventbrite integration relies on 2 data points:
1. An Oath API token granted by the Eventbrite account holder.  This should be treated as a shared secret and it's kept within our database, to avoid exposing it in code.  This is an authentication credential for every API call.
2. Organization ID - to disambiguate GBE tickets from other tickets an account holder or institution may use, all sync originates from an "organization" - this could be GBE (every year of GBE), or GBE13 (this year's conference) - but there can be only 1.  All events, tickets and purchases are found if and only if they are for an event that is being held for this organization.

If you attempt a manual "Sync" via either of the management pages previously mentioned, the system will attempt to walk you through it if any data is missing, but the way to set up this system is as follows:

1. Go to "/admin/ticketing/eventbritesettings/" - 
