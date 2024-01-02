As of the summer of 2021, we have 3 differnent ticketing/payment systems:

* Brown Paper Tickets (BPT) - has been used to handle both bidding (act/vendor) and purchase of all show & conference tickets.  This was our 1 and only payment/ticket system until 2020.
* PayPal - currently in place only for bidding - if a user has not already purchased an act or vendor fee, they are routed through PayPal to pay for their bid.  The GBE system itself, manages the nature of the fee in terms of donation vs. fixed price, and any add on options.  Paypal is purely the payment system - it takes money and puts in the conference's paypal account.  What a ticket should cost and what it grants is all within the GBE system.  At this time, Paypal integration is NOT capable of handing ticket purchase for conference or show attendance.
* Eventbrite (EB) - is configured for ticket payments as of 2021.  Eventbrite is an analog to BPT, and could be used for both bidding and ticketing - but given that paypal has already been configured for bids, this system is currently being developed for ticketing of shows and conference events

# Common Attributes:

For all 3 systems, what the user is paying for and what that gives them in the site can be managed and viewed at Special -> Manage -> Tickets and Special -> Manage -> Ticket Transactions.  All tickets will be shown on the former (regardless of payment method) and all purchases will be shown on the latter.  The "Sync with Ticketing Site", however, will only sync with BPT & EB - technically, Paypal is NOT a ticketing site, in terms of how we use it.  It is, in fact, sending us push notifications, so syncing isn't really thing we do ("sync" implies initiating a pull of data, in Paypal's case, the data is pushed via a webhook).

Under the covers, all 3 use the same data stores, so, technically, it is possible to switch between systems DURING a conference and have old purchases originating form a previous payment system be respected by the current configuration.  That's currently true in terms of Bids in GBE2021 - old bids and payments from BPT are respected although Paypal is used for current bigs and payments

# Setup

## Setting up Humanitix:

The settings are in the Admin, in Ticketing, as Humanitix Settings.

Here's how the values work:

| Value | How to use |
| ----- | ---------- |
| api_key | The API key for the account Humanitix is syncing to.  Under "Account -> Advanced -> Public API Key" (see below) |
| organiser_id | An optional filter - if used, then the only events we sync are those for this organizer.  Find the id under "Account -> Hosts" and click on the desired Host.  That will show a url like "https://console.humanitix.com/console/account/hosts/6500d613a66ab3cb5aae3110/details" - the long, inscruitable string ("6500d613a66ab3cb5aae3110" in this example) is the organiser id. Yes Hosts are organisers. |
| system | live/test = the live site, local/debug = the test site on Divio, and any developer local evironment |
| active_sync | True - means continue to actively sync, False - means stop syncing.  It's a way to stop a mess, without deleting settings |
| endpoint | The API endpoint that our system will call for getting data from Humanitix.  There is a staging system, but the main one I use is https://api.humanitix.com |
| widget_page | The URL of the widget page we've set up.  We do this with Django CMS using the Buy tickets widget.  It can have any URL, so whatever URL we use, should be set here.  If there is nothing set, the system will point to the event's URL on Humanitix. |

Where to find API Key:
<img width="917" alt="Screenshot 2024-01-02 at 2 41 58 PM" src="https://github.com/bethlakshmi/gbe-divio-djangocms-python2.7/assets/4542707/806b8479-c65e-4729-b37b-1a2fd7e5e8e9">


## Setting up Eventbrite:

All of the Eventbrite integration relies on 2 data points:
1. An Oauth API token granted by the Eventbrite account holder.  This should be treated as a shared secret and it's kept within our database, to avoid exposing it in code.  This is an authentication credential for every API call.
2. Organization ID - to disambiguate GBE tickets from other tickets an account holder or institution may use, all sync originates from an "organization" - this could be GBE (every year of GBE), or GBE13 (this year's conference) - but there can be only 1.  All events, tickets and purchases are found if and only if they are for an event that is being held for this organization.
3. (optional) Organizer ID - not the same thing as Organization - if the account for this Oauth token has more than one "Organizer Profile" - this is helpful to avoid getting future events that aren't for the Expo.  The organizer ID is the set of digits at the end of the organizer URL.  For example "https://www.eventbrite.com/organizations/info/profile/58631446153" - in this case "58631446153" is the organizer id.

If you attempt a manual "Sync" via either of the management pages previously mentioned, the system will attempt to walk you through it if any data is missing, but the way to set up this system is as follows:

1. Go to "/admin/ticketing/eventbritesettings/" - there should be no more than 2 entries:
   - test/live - the test or live hosted sites.  This should be configured to the ACTUAL Eventbrite account.  Test is a direct replica of live and data is periodically synced to test, so it has the same settings as live.
   - local/debug - the setting for developers machines - this is an account of truly irrelevant data used for test purposes only.

2. Select the correct environment or if it's not there add a new one.

3. Set Oauth - log into https://www.eventbrite.com/account-settings/ 
* Go to your account settings (icon in the upper right corner, pull down, select)
* Choose Developer Links -> API Keys from the left hand sidebar.
* If no key is listed, choose "Create API Key".  If a key is listed, use "Show API Key".  Create will walk you through giving information for creating a key.  In either case, be sure that the organization that you will be using for event creation is attached to the key.
* Copy the "Private Token" and paste it into the Oauth entry in the GBE Eventbrite Settings page (from 2)
* Select the right environment (as explained in 1).
* Save it.  

<img width="1792" alt="Screenshot 2023-10-18 at 4 35 44 PM" src="https://github.com/bethlakshmi/gbe-divio-djangocms-python2.7/assets/4542707/b766312b-dd02-4523-aef2-c97f5de15a55">

yes - there is no organization set yet, bear with me...

4. Set Organization ID - there's no easy way to see what this id is in the Eventbrite GUI.  So go to Special -> Manage -> Tickets and press Sync. If Oauth (step 3) has been configured correctly, then a list of organizations within the account will appear at the top of the page, choose the ID that fits with the name you want.  If there's no match, you should review the organizations available with the given Oauth token in step 3.  Copy the long integer for that item, and paste it into the organization ID field of the target environment eventbrite setting.

Save it (again).

5. Organizer ID (optional) - don't blame me, I didn't pick these.  The Organizer ID is an optional filter that scopes down the filter to a subset of events run by an organizer.  For example, the Professional Burlesque Society runs the Expo, while the Beautease runs our troupe's various shows.  Scratch owns the organization that holds all this (the organization ID), and then has the different organizers so that we don't import Troupe shows on the Expo site (anymore...).  The organizer ID can be found in the URL when you filter events by organizer, for example:

> https://www.eventbrite.com/organizations/events?org=11222211111

Shows only the events for the given organizer.  In this example, "11222211111" is the organizer ID.

6. Test it - go back to Special -> Manage -> Tickets - press "Sync with Ticketing System" again.  This time, if all goes well, you'll get a green success message showing the # of events and # of tickets that were uploaded.  Check that these 2 numbers are what you expect when you look at EB.  You should have that many events (upper right -> Manage My Events) for the organizer of the organization id.  And there should be as many tickets as you have made (click on the event listing, and check the "Tickets" item in the sidebar).  That includes any tickets, including hidden ones.

**You're done!!**  It's not a bad plan to reset that Oauth Token once and a while.  But this will keep working as long as both Eventbrite and GBE believe the Oauth token and Organizer are there.

> DEBUGGING TIP:  Ticketing events are automatically synced to the currently active conference.  So when a new conference is opened, make sure that events made prior to that conference are properly linked to the right conference.  For example, if GBE2024's Whole Shebang is made while GBE2023 is still running, so we can early bird sell tickets at the 2023 conference - make sure that when the burlesque expo site's GBE2024 conference is set up, the GBE2024 Whole Shebang event is moved to the new conference.  Otherwise, it will happily be hiding in GBE2023, making you crazy.

## Setting up Paypal:

Is super easy.  Go to:

/admin/ticketing/paypalsettings/

Put in the email address of the account that should receive the money.

CAVEAT - this assumes that you've also configured bids with "tickets" manually in BPT - so please do that.  The Act Fees and Vendor Fees will show what's currently configured and give you a preview of what the bidder will see.

## Setting up Brown Paper Tickets:

Is done here:

/admin/ticketing/brownpapersettings/

The developer token and client username are elements that are connected to the BPT account.  Someday I'll write better instructions.  Last Poll Time can be suspicious - it's the last time we actually uploaded anything, not the last time the script or manual sync was run.

# Syncing Functionality

## Humanitix
Round 3.  We switched to Humanitix both to save money and to get a long wished for functionality - the ability to track the consumption of tickets which are also sold as part of packages.  These tickets are finite resources - for example, our theater shows have only so much occupancy, and yet we won't sell out of that space with Whole Shebangs - so we need to track how those seats are consumed through individual show tickets, Whole Shebang sales, and Socialite sales.  Humanitix is the first system ever to give us that.

Like Eventbrite, Humanitix uses the idea of an Organisation (yeah, spelled the British way) to do filtering.  The API key may have access to multiple hosts, but the optional "organiser_id" limits what we sync to only the 1 Host (aka Organiser).

Syncing works exactly like Eventbrite, although the mechanics of the API are different and the design is different.  We assume that:

 - there is 1 Event per conference - so the Conference is the Event.  That makes the event a lot less interesting.
 - the ticket types and the ticket packages (which are collections of ticket types) are equivalent to our Ticket Items
 - Also - ticket types can be linked to our scheduled events (just like ticketed events could)
 - And Ticket Packages can be specified to be Whole Shebangs or Conference Only - to make it easy to make something show up for almost all of our scheduled events.
 - we will use the [buy tickets widget](https://humanitix.atlassian.net/wiki/spaces/CS/pages/1228538204/Sell+tickets+and+showcase+events+on+your+website+with+widgets?parentProduct=JSM-Portal&parentProductContentContainerId=10114&initialAllowedFeatures=disable-login-flow.disable-share&locale=en-US#%5BhardBreak%5D%F0%9F%8E%AB-Buy-tickets-widget) that Humanitix gives us.  Which means our old buy tickets page is NOT updated for the new way of looking at tickets.
 - we do sync regular costs and minimum donations.  We don't sync price lists that are pick lists.


## Eventbrite

EventBrite is the latest integration, and it builds on the others and lessons learned.  Event brite includes a concept of "Organization" - the organization_id is the corner stone of how syncing is done.  Event, Ticket Class, and Orders (in the Eventbrite vernacular) are synced respectively to TicketingEvent, TicketItem and Transaction.  The Profile in Eventbrite is matched to a Purchaser and User in ticketing through the email of the eventbrite purchaser and the BPT_Email of the user.  

We have two management pages in Special - Tickets and Ticket Transactions - the Sync buttons of these to pages syncs the Events/Ticket Items and the Transactions, respectively.  Once a data point has been synced, it is no longer ever synced again, even after updates in EB.  These two buttons sync separate sections of the system - and give a fair number of configuration tips, and error messages.  If BPT and EB are both turned to "active_sync" in their settings - then both systems will be synced simultaneously with these two buttons.

Lastly - the command "python manage.py sync_eb_transactions" will do the effect of BOTH of these sync buttons and sync everything chained to this organization id automatically.  If run on a command line, it will report logs and system output.  It is meant to be linked into a cron job..

As of #404 - there are now two new features in EB syncing that the other mechanisms do not have:

- Refunds - the sync will get ALL transaction (ticket) states.  If the state is "Not Attending", then the transaction is REMOVED from our system, as it's considered refunded or at least not valid anymore.  All other known eventbrite states get synced as valid transactions.  If there is an unrecognized state, the system will throw an error.  This is visible on the transaction sync page if it's done manually.
- Attendee changes - the "Purchaser" and the account linked in our system is pulled from the information that Eventbrite gives as the "attendee" - NOT the "ticket buyer".  As of #404, if we change the "attendee" in Eventbrite, the GBE will sense it on the next sync and will switch the Purchaser on the GBE side to that new attendee.  As with all other transaction syncs, it will attempt to match it up to an account based on the email and the user's account's "purchase email" (formerly BPT email) - which is their regular account email unless we've configured it differently.

## Brown Paper Tickets

