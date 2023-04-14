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

# Specific Events
/scheduling/details/<_event_id_>

- **event_id** = the unique id for this event, the gbe event, not any particular scheduling instance.  All scheduled times are shown with the event on this page.

# CALENDAR Paths	
/calendar/<_calendar type_>?

- **calendar type:**  One of the following words:
  - General = All shows, and special events - everything that is not a conference class and not a volunteer opportunity
  - Conference = conference classes
  - Volunteer = the volunteer opportunities (not the staff areas, just the volunteer slots)

That gives the first day of the default conference (first current or upcoming conference).

Add ons in the GET request:
- day=mm-dd-yyyy = shows the events of the given calendar type for the given day.
- conference=<_conference_slug_> - the shortened form of the conference, typically GBEYYYY or GBEYYYY_summer - gets the first day of the given conference (unless also used with day)


## Privileged Calendar paths

/scheduler/export_calendar/

Exports in guidebook format the calendar bookings of the current conference.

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