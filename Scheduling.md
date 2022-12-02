The scheduling system connects to the bidding system in that:
- Shows contain acts which are cast through the act bid acceptance process
- Classes are proposed as class bids, and then booked as events on the schedule.

The scheduling system has these types of events, each with some particular qualities:

- Classes:
    - Master
    - Conference - Lecture, Panel, Workshop, Movement
    - Drop-in
- Shows
- Special Events 
- Volunteer slots
- Rehearsal slots

As of the refactor in Dec. 2022, the leaf nodes of this tree are how we actually store the data.  Everything else (like "Classes", "Conference") is a concept that we use for sanity, but not directly expressed in the data.

# Schedule Management
_Current Permissions needed:_  'Scheduling Mavens', 'Admins'

On the Website - the menu item:
Special -> Schedule -> All Events

Will get you to our [scheduling page](https://www.burlesque-expo.com/scheduling/manage).

![Screen Shot 2022-08-02 at 9 28 38 AM](https://user-images.githubusercontent.com/4542707/182386543-ec6631f2-4095-4aa0-b64c-8c2d606faf15.png)

This looks like a big page of nothing… but it’s actually a filter.  It defaults to the currently active conference (GBE2023 as of the writing of this doc) - which is empty as the conference starts up. Once it’s loaded with data, choosing the checkboxes at the top and pressing “Filter” will get you what’s booked for the conference. 

There are 3 filters:
- By Day - dynamic based on what dates have been configured for the conference
- By Calendar - we show 3 different calendars:
    - **General** - everything except the Conference classes and volunteer opportunities.  These events are all open to the public as a variety of ticket prices.  Events include - shows, special events, drop-in classes, master classes, vendor hall hours [Example](https://www.burlesque-expo.com/calendar/General?day=09-04-2021)
    - **Conference** - all the Conference Classes.  Conference classes are ticketed as a bundle - either by day or as part of a package like the Whole Shebang.  This is what the Conference Coordinator manages.  [Example](https://www.burlesque-expo.com/calendar/Conference?day=09-04-2021)
    - **Volunteer** - all the volunteer slots.  We expect anyone "attending" these is up for helping. :) While the volunteer slots do show up in the regular calendar [format](https://www.burlesque-expo.com/calendar/Volunteer?day=09-04-2021), the way most folks are expected to interact with it is via the [volunteer signup](https://www.burlesque-expo.com/scheduling/volunteer_signup)
- Staff Areas - "tags" around a collection of events that signify a type of work that needs to be done and managed.  Ideally staff areas have staff leads that manage them, and then a collection of volunteer slots that that lead oversees.  They may be areas that run all expo long (like registration and security) or that happen in a series of important bursts - like load in, strike, rehearsal and show times for lighting, audio, and general crew.

Within a filter is additive, between filters is exclusive.  Meaning:
- if you select Sept 2 and Sept 3, you will get all events on both days.
- if you select Sept 2 and Registration - you will get only the registration events that happen on Sept 2.

When the list of events is shown, the options are:
- eye - view the public view - this can be a link you share to the public, it's also what users see from the public calendars
- pencil - edit - change any aspect of the event
- papers - copy - copy the event, either within the conference or across conferences
- trashcan - delete

Shows are extra special - they also have a "Dashboard" button that lets a whole other set of rules (including the ones here) to see Show-specific information - like rehearsal slots, performers, volunteers and show tech info.


![Screen Shot 2022-08-02 at 9 35 21 AM](https://user-images.githubusercontent.com/4542707/182388139-e1eb42fd-1c28-4526-b2e3-3e1c8f119572.png)


# Bulk Copy

This was built to save a LOT of clicking and editing, and cut/copy/pasting.

​​​​​​Bulk copy lets you pick a staff area, show or any event, and copy it & all it’s volunteer shifts (or any other event type) to another conference on a given day.  It’s started by selecting the copy icon to the right of the desired Staff Area or in the Action column of the desired event.  (See image below)

**Step 1 - pick the conference and staff area or event to copy from.**

**RECOMMENDATION**: 
Bulk is most useful if you copy a staff area, or a parent event with a lot of sub events.  Staff Areas and Shows, in particular, are like containers aggregating a bunch of other volunteer areas or (in the case of Shows) rehearsal slots.  

![Screen Shot 2022-08-01 at 9 40 58 AM](https://user-images.githubusercontent.com/4542707/182389621-81d9dbff-6c58-4ac0-8105-6f8f24d300cc.png)

**Step 2 (below) - Pick the target (destination) for your copy.  **

The target has to be within an active/upcoming conference.  Conferences that have been set to "completed" are not eligible for copying (can't change the past!).

_Option 1 - copy TO a target staff area or event_

This is only useful if you already have something set up in the active conference.  When copying, the system assumes you're copying between the same thing - ie, if you are copying events within a staff area, then it assumes you want to copy to another staff area.  If you are copying a show or other parent event, then it assumes the target is another event.  Option 1 gives you a list of what's available.  If the list is empty, this is not a viable option, use option 2.

The most likely case of this is for something that is already being promoted - for example, we often create the show events early in the conference lifecycle to start promoting them for act submission.  But we set up rehearsal slots, and volunteer positions later on when the schedule gels.  At that time, we may want to copy *to* the already advertised shows from our past shows.  That's where this option is most useful.

_Option 2 - copy from the top_

This option creates the top level thing - staff area, or event - that you chose to copy, as well as all it's sub events (ie, children).

The trick on this one is to pick the day that the first shifts start.  From there, the logic will match previous conference’s start day to the target conference’s start day.  For example:
> Mostly our conferences start on Fridays, with a first reg desk shift at 2PM, and the second shift at 6, and then on Saturday, the first shift is 8 AM.
> If you pick GBE 2023, and Thursday, the first Registration shift will be Thursday at 2, then the second is Thursday at 6, and then Friday at 8AM.  It’s usually easier to do that, and then minor edits later on.

**ALSO** - it's required that you pick a default room.  Rooms have to be specifically affiliated with a conference, and only the rooms for upcoming conferences will be shown.

![Screen Shot 2022-08-01 at 7 10 03 PM](https://user-images.githubusercontent.com/4542707/182390659-2141b4db-d5ba-40c8-8df7-3d0c0318d78b.png)

**Step 3: Pick what you want to copy**

The tool will pull up all the child slots for this staff area or event, and let you deselect any that you don’t want to copy.  This copy operation can be repeated, so it’s OK to deselect an event and then find you need it and copy it later.

What’s shown on the list is what the dates of the copied events will be… so if my attempt to explain the math of step 2 confused the hell out of you… this should hopefully show you exactly what you’re getting.
NOTE:  This is the point where a whole lot of changes are set in the system.  If you don’t want anything to happen, cancel now, by navigating away from this page.

![Screen Shot 2022-08-01 at 7 18 07 PM](https://user-images.githubusercontent.com/4542707/182392688-58ba92b4-d46d-4942-8a0c-fd8aa0c6ff7d.png)

ALSO NOTE - this is a wizard.  If you really don’t like what you’re getting, you can click on the “Coping - <staff area>” header it the top dark grey box, and you can repeat step 2, to get a different set of data.  No harm done.

**Step 4 - Finishing**

When the copy is done, you’ll be returned to the scheduling page for the target conference.  The series of green boxes shows every event that was copied. The filtered events show only the first day of the conference, so not every event may be shown in the table.

![Screen Shot 2022-08-01 at 7 24 18 PM](https://user-images.githubusercontent.com/4542707/182392908-4298682c-0beb-4016-9e69-8a3a25a9ecda.png)

# Aspects of Event Type

We base quite a lot of business logic around what "type" an event is.  In the code, this is now "event_style" just because "type" is a reserved word in Python.  In all user-facing pages (except Admin), it's "type".  An event can only have 1 type, and it MUST have a type.  

Types define a lot of stuff, including:
- what calendar the event shows up on
- what tickets it tells users it's eligible for
- how the system will let you assign people/roles to the event
- whether the system will let you allocate volunteer slots or rehearsal slots to the event
- how the system lets public users interact with the event

"Public users" = users who have an account with us, but who have no other privileges.  This is the super set (ie a privileged or special user is also a public user)
"Special users" = users who *are* interacting with the Expo in some approved/assigned/designated way.  This includes users given explicit privileges (like Act Coordinators), but in this context, it also means folks like teachers or performers - who are special during the time of the conference they are helping with, but then not special outside of that context.

In doing a refactor, I realized a lot of this is hard coded and it deserved a giant table for non-coders.  Perhaps in the long run, we could refactor this into logic that is controllable in the database.  It would be a must-have for more than 1 conference to use it.  For us, we've never changed it, so it hardly seems necessary.

| Type            | Copyable | Calendar | Ticketing | Assignable Roles | Volunteer Slots | Public User | Special User | Email |
|-----------------|--------- | --------- | --------- | -----------------|-----------------|-------------|--------------|-------|
| Lecture         | No | Conference | "Most", and "Conference" | 'Teacher' | No | Can show interest before scheduled time, Can evaluate after scheduled time | Teacher can see who is interested | Conference Coordinator can email all Conference Classes collectively, they can also see individual emails for each class |
| Panel           | No |  Conference | "Most", and "Conference" | 'Moderator', 'Panelist' | No | Can show interest before scheduled time, Can evaluate after scheduled time | Teacher can see who is interested | Conference Coordinator can email all Conference Classes collectively, they can also see individual emails for each class |
| Workshop        | No |  Conference | "Most", and "Conference" | 'Teacher' | No | Can show interest before scheduled time, Can evaluate after scheduled time | Teacher can see who is interested | Conference Coordinator can email all Conference Classes collectively, they can also see individual emails for each class |
| Movement        | No |  Conference | "Most", and "Conference" | 'Teacher' | No | Can show interest before scheduled time, Can evaluate after scheduled time | Teacher can see who is interested | Conference Coordinator can email all Conference Classes collectively, they can also see individual emails for each class |
| Master          | Yes | General | individually ticketable | 'Teacher', 'Volunteer' | No | Can show interest before scheduled time | Teacher can see who is interested | Schedule Mavens, Registrar, Volunteer Coordinator, Staff Lead - can mail to any or all |
| Drop-in         | Yes | General | "Most", individually ticketable | 'Staff Lead', 'Teacher', 'Volunteer' | No | Can show interest before scheduled time | Teacher can see who is interested | Schedule Mavens", Registrar, Volunteer Coordinator can email all Drop-in class participants (filterable by role) collectively for all drop-in classes in a conference |
| Shows           | Yes - with children | General | "Most", individually ticketable | 'Producer', 'Technical Director', 'Stage Manager' | Yes | Can show interest before scheduled time | Performers can sign up for rehearsals and set act tech info, Staff leads, Stage Managers and other privileged users get show dashboard | Producer, Technical Director, Stage Manager, Act Coordinator, Schedule Mavens, Registrar, Volunteer Coordinator, Staff Lead - can mail to any or all |
| Special Events  | Yes - with children | General | "Most", individually ticketable | 'Staff Lead' | Yes | Can show interest before scheduled time | Report available for Staff leads of event to show volunteers | Schedule Mavens, Registrar, Volunteer Coordinator, Staff Lead - can mail to any or all |
| Volunteer slots |  Yes - can set parent |Volunteer | _None_ | _None_ | No | Can signup for upcoming slots, this may or may not require approval.  Only available if there are not yet enough volunteers for the slot | Staff leads and other privileged users can approve if approval is required. They also can get a report of all the slots in their Staff Area, Special Event, or Show | For email, treated as a sub-part of any event that is its parent.  Also emailable through Staff Areas | 
| Rehearsal slots |  Yes - can set parent |_None_ | _None_ | _None_ | No | _None_ | Performers can sign up for slot as long as the slot is not full | Part of show dashbaord (see Shows) | 
| Staff Area*     |  Yes - with associated events |_None_ | _None_ | 'Staff Lead' | Yes | _None_ | _None_ | Schedule Mavens, Staff Lead, Registrar, Volunteer Coordinator can email Volunteers in any Staff Area |

**Staff Areas** - are not truly events, they are a way to collect events.  They don't have start/end times, but they can have a leader and a description.  A Staff area is mostly good for collecting volunteer slots - for example the Audio Director may want to have a way to look at all Audio volunteer slots for all shows.
**Copying ** - available in scheduling.  It can be between conferences, or within one conference to save data entry effort.  The TLDR = we can't copy events if they have bids associated with them (ie, Class bids), because it just got weird to try to copy the bid across conferences.
**Calendar** The Calendar refers to the publicly visible schedule of events.  
- The Volunteer calendar shows up two ways - it can be displayed the same way as Conference and General with time flowing top to bottom, and events as blocks organized by start time.  Or as a left to right time view with blocks showing exactly how long an event is.  The latter is less mobile friendly, but easier to show what you are really committing to, so we use it as the Volunteer recruitment page.  No other event type has this type of display.
- Rehearsal Slots are not on any calendar.

**Ticketing**
- "Most" is labeled in most places as our "Whole Shebang".  Effectively, it covers everything except Master classes, and Volunteer/Rehearsal slots (which are both effectively free).
- "Conference" is 1:1 with the stuff on the Conference calendar.
- "Individually Ticketable" means that in addition to any packages, we can also attach this event to a ticket that explicitly includes this event.  A ticket can include more than 1 event.

**Email**
Primarily refers to the functionality in Special -> Contact -> Roles by Email.  In general, if the role can be attached to the event, then it can be emailed.  The bulk email functionality gives different access to different users, which is what's being described.  In various reports and tables, a privileged user can also see individual emails and make contact from there, but that's not what this is describing.
