As of June 2023, we have a new way of relating to users.  There's no big difference in any of our flows, but the way the whole things works is subtly different, and will most deeply affect admins.  Hopefully for the better.

# The Basic Idea

## Users

**Users** are the basic Django construct.  They haven't changed, in fact they are very hard to change.  Any Django-based add on that we would use expects users to work like they do in Django out of the box, so it's not great to change them.  Users are the most simple basics about a person and their login - username, email, password, last login, first and last name.  And then all the privileges & roles we give them.  In the June 2023 redesign, I made sure that users are also the bedrock of our scheduling, which previously depended on our other business logic.  This should speedup any case were a user wants to see their schedule - the search should be a lot simpler and faster.  We have added a check to make sure that a user doesn't make two user accounts with the same email.

## Profiles

**Profiles** are an add-on to users to give us what we want per-user that Django doesn't give us - like phone (required for any interacting w the expo in any way we rely on -- volunteers, performers, teachers, etc).  Also email preferences, location, and all the other stuff you see in Update Profile, which is a blend of user data and profile data.  We expect User + Profile to be 1 to 1 to actual human being.  They can (and do!) outwit us by using 2 different emails... but this is a core assumption.

## Bios

**Bios** replaces the old concepts of Persona, Performer and Troupe.  A bio is the public information about a contributor to the Expo which the participant can tweak at any time.  They connect a Bio to a bid (Act, Class, Costume - costume is optionally connected to a bio), and can have numerous bios with the same name, as long a they have different labels.  This lets us offer things like a different teacher bio vs. performer bio for a person who's doing both things.  In the new world, a Bio doesn't care if you are 1 person or many people.  A bio is a bio.  There's 1 per act, class or costume. 

Every Bio has a "contact" who is the owner of that bio.  Technically, any bio could have a "contact" and then a set of people who are actually performing, but in practice, with solo performers the contact and the person performing are the same, while with troupes, the contact MAY be one of the performers, but doesn't have to be.  There's a delineation between who is scheduled for stuff vs. who's in charge of dealing with the bio and the scheduling.  A big part of this refactor was cleaning and clarifying this.

As of 2023, we've changed the Bio Membership logic so that members of a multiple person group are booked as part of the act tech information if and only if the act has been accepted.  We don't care who the troupe/group members are otherwise, and when an act is submitted, we ask only "how many people are in it?" and "what are their names". The goal here is to separate the idea of "how many performers are in the act?" with "how many people are in the troupe" - we provide performer comps based on the performers in the act.

## Businesses

**Businesses** there's no change to businesses here, but it bears pointing out that Businesses do NOT equal Bios.  Businesses are like Bios - in that they give a public description of something and are used as part of vendor bidding.  But there's some subtle differences - most importantly - all users attached to a business are equal owners, anyone can change anything, and businesses aren't scheduled for events.  We have vendor hours, but we don't book them for this and we don't really need to.  So Bios and Businesses are NOT interchangeable.

# Design of Scheduling

This section is most relevant to developers.  A big part of the new design is to clarify our three bits of the system:
1 - GBE - all bidding activity and management, public bios, user data, access control, reporting, email contacts and anything that crosses over between systems.  When in doubt - put in GBE.
2 - Scheduler - the core of which is Events (things that have a start/end time, a title and description) which then have locations and people assigned to them.
3 - Ticketing - who paid for what - focuses on taking data from a payment system and integrating it with our data.

Now, all 3 match to a Django User, and have their own expressions of their view of the user when necessary.

Ticketing uses a "Purchaser" - which hasn't changed.

As of this redesign, Scheduler uses "People" and "PeopleAllocations".  

## People

**People** are the schedulable elements that get linked to an event.  There's a nuance here that you allocate _collections_ of people as a unit when you allocate troupes.  Individual troupe members don't join/quit an event - they join/quit the troupe.  Example - if the Expositionettes for 2023 are in the Main Event and one of them gets busy that night, they withdraw from the Expositionettes, they don't withdraw from the Main Event show and the Main Event rehearsal.  As such, we have "People" with is one more Users who are booked for something.  You could argue that a member not doing a certain show does NOT kick them out of a troupe because the troupe will do many other shows, rehearsals and venues - which is completely true.  But we only care about their involvement in GBE, and for the most part, a "troupe" is defined by how they participate with us.

**People** also includes a link to class name & id (i.e. the model class in GBE and the object's primary key), which gives GBE a way to say "this is the entity in my logic that is represented by this group of people".  I specifically chose a loose coupling here rather than a direct ForeignKey or ManytoMany relationship to allow the flexibility to expand GBE model classes without having to make further changes to Scheduler.  Scheduler should never, ever care what the class name and class id are - it should just pass them along via any IDD call.

People are 1:1 to with the given class name & id combined with a given "commitment" class name & id.  At present, the only "commitment" used in the system is Acts.   While scheduler doesn't care about this, it means there is exactly 1 People for each Bio/Act combo, each Bio that does something else (like teaching) and for each Profile... at most.  If a user never ever gets involved with any event in the Expo, they won't get a People object in scheduler.  So two examples:
- A participant in GBE who buys a Whole Shebang but doesn't use our "favorites" feature, doesn't bid, and doesn't volunteer for anything - will not have a People object.  If that participant then does any of the above and gets attached in any way to an event, a People object will be created.
- A participant who is teaching, performing in 2 solo acts this expo, and volunteering for a shift will have 4 total People, even if they have only 1 Bio.  They will have - 1 for the Profile doing that volunteer shift, 1 for the Bio as teacher (which has no attached commitment), 1 for Bio doing the first act, 1 for the Bio doing the second act - because each act is a second commitment.  If that same participant comes back next year and gets accepted for another class, another act and another volunteer slot, they will get ONE additional Bio - for that newly accepted act.  The other people will persist year over year.
- A participant with multiple Bios could have an even more complicated setup.  For example - Betty may have "Elizabeth Kelly, tech goddess" as a bio, and "Betty Blaize, teacher" and "Betty Blaize, performer" and contact person for the Peacemaker troupe.  That means that she has a different People object for each of these - because the scheduler, she's got 2 different teacher identities.  That said, any conflict detection will cover ALL of these identities, since they all boil down to 1 user account.

## People Allocations

**PeopleAllocations** are the data link between People and Events - a teacher teaching a class, a troupe doing an act in a Show, a volunteer volunteering - are all allocations.  In the previous design we used "ResourceAllocations" for everything - both people and locations. This created a long line of inherited models to provide the abstraction necessary to accommodate that ambiguity.  In short - it wasn't worth it.  It both required an unnecessarily large set of database joins, and a real research project to build or debug anything new.  Now - PeopleAllocations allocate people.  And ResourceAllocations allocate locations.  Someday in the future, I hope to remove the Resource Allocations and simplify location booking too, but that's outside of the current scope.

**PeopleAllocations** holds the nature of the commitment - for example is there a role?  If there's an act involved, there's also an Ordering object attached to the PeopleAllocation to describe the nature of a commitment (the Act), if it's featured, an MC or what have you, and what the act's order is in the show. But the core of a PeopleAllocation is that it connects 1 event to 1 group of people.  When the person is unbooked, the PeopleAllocation is destroyed, but the People remain.  A thing to note - because membership in people is now linked to the Act - the People object now holds the identifying information for the act - because these People are *for* this Act.  

Going back to our example -
- Devastasia - if Devastasia MCs Star Bras and then performs in the Deacon Giles Opening Night show but uses the same Bio for both activities, then she's actually got 3 different PeopleAllocations - 1 for MC of Star Bras attaching the show to her and her Bio with the role of "Performer", with a special note that she's an MC and so she's shown as a featured performer on the event, 1 as a "Performer" for the rehearsal for Star Bras, same People object, 1 for being a performer in the Deacon Giles show... which didn't have any rehearsals.  If she also teaches, she'll have another PeopleAllocation, with the role of Teacher.  They could all use the same Bio, but they reflect different types of involvement.
- Brilee - OTOH - a super duper volunteer - is part of 4 PeopleAllocations for her role in the Expo Coven, and the Peacemaker corps (but she shares these w. the rest of the troupes) two shows, two rehearsals, and then her Profile is a People object with MANY PeopleAllocations for all the stuff she volunteered for.  Since she did not teach or perform solo, she needs no soloist Bio.

## Counting

Another responsibility of the Scheduler system is counting.  It keeps track of how many commitments of what type are associated with a given Event and it holds the knowledge of what the maximum count can be.  For example:
- there's a maximum volunteer count, and a number of volunteers currently approved for a given Event.  Hiding the event when we are at the Max is GBE's job, but reporting a warning when booking a volunteer and going over the max - is the Scheduler's job.
- there's a max count of performers per rehearsal.  In this case, the count is the acts, not the people.  A troupe of 12 is 1, a soloist is 1.  Same division of labor - Scheduler reports the max and the count of current allocations, GBE chooses not to over rehearsal slots that are at capacity.

So - "count" is really a factor of what role and how many PeopleAllocations, not really how many users.

# Use Cases

We do a lot of stuff to communicate with bidders and those who have been scheduled into various events.  Here's a general break down of how that works, particularly in light of troupes where the troupe (bio) contact may or may not be a member of that group.  For soloists (teachers or performers), the person holding that bio gets all the things listed in both bio contact and bio membership.

| Use Case  | Bio Contact | Bio Membership |
| --------- | -------------- | ----------- |
| Bio management | Can create, edit and (for troupes) change membership. Can Delete if the bio hasn't been used in any active bid/event in any expo. | Can see all parts of the bio. |
| Bidding | Can create, edit, and submit.  After submission - can view | Can view |
| Act Tech Info | Can set tech info (including rehearsals), get reminders when tech info is incomplete | Can view the tech info sheet the same way it's seen on the show dashboard. |
| Emails*  | Receives emails sent via "Contact -> Bidders by Email".  Changes to a bid's scheduling (ie, Act withdrawn, rejected) sent to contact.  | Receives emails sent via "Contact -> Roles by Email" and via the Show Dashboard. |
| Personal Schedules** | Events not shown on contact's schedule | Events shown on all member's schedules |
| Badging and Comps | Don't get badges, don't get comps | All members get any badges and comps they are entitled to based on their participation. |



*: Note - if a contact is not a member, the contact won't get communication targeted at the people who are scheduled for an event.

**: Includes the schedules shown on the user's Dashboard, the Welcome letter mailed and given to the user, and reports showing schedules.

# FYI 
When this change was made, the migration touched all act, class and costume bids, all events, all bios, and all profiles.  Areas that tracked a "last update" field will show the date of the migration rather than the last time a user touched the data.  This is particularly relevant to all bids where the last updated date/time is shown on the review summary pages.

There were 2 migration events:
1. - June/July - to move the Troupe/Persona to Bio and create the People concept.
1. - September - to change troupe membership management and move act commitments to the People level
