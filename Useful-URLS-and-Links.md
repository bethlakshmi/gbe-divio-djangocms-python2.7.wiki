# Test Server
https://burlesque-expo-stage.us.aldryn.io/
# BIDDING Paths	
<table>
<tr>
<td>Create Class</td><td>/class/create</td>
</tr>
<tr>
<td>Create Act</td><td>/act/create/</td>
</tr>
<tr>
<td>Vendor Bid</td><td>/vendor/create/</td>
</tr>
<tr>
<td>Panelist Bid</td><td>/conference/volunteer/</td>
</tr>
<tr>
<td>Class Idea</td><td>/class/propose</td>
</tr>
<tr>
<td>Volunteer</td><td>/volunteer/bid/</td>
</tr>
<tr>
<td>Costume Bid</td><td>/costume/create/</td>
</tr>
</table>
	
# EVENT LISTING Paths	
<table>
<tr>
<td>All Events for a conference</td><td>/scheduling/view_list/?conference=GBE2016</td>
</tr>
<tr>
<td>Special Events</td><td>/scheduling/view_list/Special?conference=GBE2016</td>
</tr>
<tr>
<td>Conference Classes</td><td>/scheduling/view_list/Class?conference=GBE2016</td>
</tr>
<tr>
<td>Shows</td><td>/scheduling/view_list/Show?conference=GBE2016</td>
</tr>
<tr>
<td>Volunteer Opportunities</td><td>/scheduling/view_list/Volunteer/?conference=GBE2016<br><br>
Also has a filter for staff area at the top.  It's a GET filter, so if you invoke it, you can also copy that URL and have it repeat the filter.</td>
</tr>
</table>

The "GBE2016" is the slug for the conference.  Slugs can be set in the Admin pages, each conference has a slug.  So, if you want GBE 2015, it's "GBE2015" unless someone changes the slug.

Volunteer events also have a filter for staff areas.  The filter adds "staff_area=<id of area>" for each staff area selected.  The ID is the obscure reference number of that staff area for that conference.  The outcome is deterministic, but not easy to read.  So good for emails, but not great looking.  Also not good for menu inclusion because GET request fields are not parsed by our active menu item logic.

# Specific Events
/scheduling/details/<_event_id_>

- **event_id** = the unique id for this event, the gbe event, not any particular scheduling instance.  All scheduled times are shown with the event on this page.

# CALENDAR Paths	
## Default calendar
/calendar/<_calendar type_>?

- **calendar type:**  One of the following words:
  - General = All shows, and special events - everything that is not a conference class and not a volunteer opportunity
  - Conference = conference classes
  - Volunteer = the volunteer opportunities (not the staff areas, just the volunteer slots)

That gives the first day of the latest conference - either the first upcoming or current conference, or the most recent past conference if no current conference is available.

## Calendar for a Day
/calendar/<_calendar type_>/<_day_>?

- **calendar type:**  Same as above for default calendar.
- **day:** mm-dd-yyyy = shows the events of the given calendar type for the given day.  This has to be a ConferenceDay assigned to the Conference (in the admin).  

## Add on for either case:
- conference=<_conference_slug_> - the shortened form of the conference, typically GBEYYYY or GBEYYYY_summer - gets the first day of the given conference (unless also used with day)

## Volunteer Calendar
/scheduling/volunteer_signup?day=<_day_>

- Optional - **day:** mm-dd-yyyy = shows the events of the given calendar type for the given day.  This has to be a ConferenceDay assigned to the Conference (in the admin).  Same as the regular calendar, but the format is different.

The volunteer calendar displays quite differently, with popups describing the commitments, an ability to volunteer directly from the calendar and a view built to show ALL volunteer events for a given day - which can get very long, so time is displayed left to right, and events are shown top to bottom.

It requires that the person be logged in with a user account and active profile to see it.  Trying to get to it without being logged in will trigger the system to send you to a login/account generation flow with an alert message.

In order to sign up, the volunteer must also have a first name, last name and phone number in their profile (normally not required), and not having these will trigger an in-popup request to enter them.

NOTE:  The ?day=<day> part of this URL won't work with our menu system active logic.  It's not advisable to put this into the menu system, anyway - because we need the user to be logged in, so showing day-by-day volunteering in the menu system is a bit of a tease.  If we want that, let me know - it is possible to create logged-in-only menu items.


# OTHER Paths	
<table>
<tr>
<td>Fashion Faire</td><td>/fashion_faire/</td>
</tr>
<tr>
<td>ticket lists</td><td>/ticketing</td>
</tr>
<tr>
<td>news list</td><td>/news/list</td>
</tr>
</table>