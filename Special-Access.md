### How To...

In order to grant a user privileges, you yourself must have the ability to login to the Admin section of the GBE website (http://gbeadmin.webfactional.com/admin/).  If you're already logged into your GBE account, and have 'Staff' permissions, you'll be able to get there.

Once on the admin page, go to click on the link _Users_ in the pane **Auth** (the first box) to get a list of registered users. 
Click on the one that you'd like to modify. 
You will see a section for "Groups" and a list of groups that you can add (or remove). Each of the Groups corresponds to a set of privileges: Act Review; Ticketing; etc.  Make the changes you wish to (add or remove Groups), and click **Save** in the lower right corner of the page.  That user now has those privileges and those pages will appear in the **Special** menu for that user.

Current groups are:
* Act Reviewers
* Act Coordinator
* Class Reviewers
* Class Coordinator
* Volunteer Reviewers
* Volunteer Coordinator
* Vendor Reviewers
* Vendor Coordinator
* Scheduling Mavens
* Tech Crew
* Technical Director
* Ticketing - Admin
* Ticketing - Edit Item
* Ticketing - Transactions
* Registrar

Also - we have the following special roles that come about from relationships that are not User assigned to Group in the admin:
* Staff Lead - user is set as a Staff Area's Staff Lead in any current/future conference Staff Area
* Technical Director, Producer, Stage Manager (SM is NEW Jun 2021) - user is assigned this role in the event, and gets permissions from the role.

## What does what, right now

Special Menu items:

from django.core.urlresolvers import reverse

* Contact...
    * Bidders By Email
        * Act Coordinator
        * Class Coordinator
        * Costume Coordinator
        * Vendor Coordinator
        * Volunteer Coordinator
    * Roles By Email
        * **Act Coordinator** - can email the following person to event relationships "Performer", "Stage Manager", "Technical Director", "Producer".  Can only email roles associated with shows.
        * **Class Coordinator** - can email the following person to event relationships "Interested", "Panelist", "Teacher", "Moderator"
        * **Producer** - can email the following person to event relationships "Performer", "Volunteer", "Staff Lead", "Stage Manager", "Technical Director", "Producer".  Can only email roles associated with shows.
        * **Registrar** - can email any role, any event
        * **Schedule Mavens** - can email any role, any event
        * **Staff Lead** - can email the following person to event relationships "Volunteer", "Stage Manager", "Technical Director". Can email any event.
        * **Stage Manager** - can email the following person to event relationships "Performer", "Volunteer", "Staff Lead", "Stage Manager", "Technical Director", "Producer". Can only email roles associated with shows.
        * **Technical Director** - can email the following person to event relationships "Performer", "Volunteer", "Staff Lead", "Stage Manager", "Technical Director", "Producer". Can only email roles associated with shows.
        * **Volunteer Coordinator** - can email the following person to event relationships "Interested", "Volunteer", "Staff Lead", "Stage Manager".  Can email any event.
* Manage...
    * Email Templates
        * Act Coordinator
        * Class Coordinator
        * Costume Coordinator
        * Scheduling Mavens
        * Vendor Coordinator
        * Volunteer Coordinator
    * News Articles
        * Anyone who can email users - ie, all the privileges under "Contact -> Bidders by Email", "Contact -> Roles by Email" and Mail to Person view (attached to Manage Users) - which adds Ticketing - Admin
    * Tickets',
        * Ticketing - Admin
        * Ticket Transactions
        * Ticketing - Transactions
    * Users',
        * Act Coordinator
        * Class Coordinator
        * Costume Coordinator
        * Registrar
        * Staff Lead
        * Ticketing - Admin
        * Vendor Coordinator
        * Volunteer Coordinator
* Report
    * Most Reports - NOTE - underneath this, there is yet another layer of complexity, as these reports were jammed in a long time ago, so different reports on this page have different access rights.
        * Act Coordinator
        * Class Coordinator
        * Costume Coordinator
        * Vendor Coordinator
        * Volunteer Coordinator
        * Tech Crew
        * Scheduling Mavens
        * Staff Lead
        * Ticketing - Admin
        * Registrar
    * Class Evaluations Report
        * Class Coordinator
    * Class Interest Report
        * Class Coordinator
        * Scheduling Mavens
    * Print Schedules
        * Act Coordinator
        * Class Coordinator
        * Vendor Coordinator
        * Volunteer Coordinator
        * Scheduling Mavens
        * Staff Lead
        * Ticketing - Admin
        * Registrar
    * Volunteer Staffing Reports
        * Act Coordinator
        * Class Coordinator
        * Costume Coordinator
        * Vendor Coordinator
        * Volunteer Coordinator
        * Tech Crew
        * Scheduling Mavens
        * Staff Lead
        * Ticketing - Admin
        * Registrar
* Review',
    * Acts
        * Act Reviewers
        * Act Coordinator
    * Act Tech Info
        * Tech Crew
    * Classes',
        * Class Reviewers
        * Class Coordinator
    * Costumes',
        * Costume Reviewers
        * Costume Coordinator
    * Proposals
        * Class Coordinator
    * Vendors
        * Vendor Reviewers
        * Vendor Coordinator
    * Volunteers
        * Volunteer Reviewers
        * Volunteer Coordinator
        * Staff Lead
* Schedule
    * All Events
        * Scheduling Mavens
    * Acts
        * Act Coordinator
        * Scheduling Mavens
    * Export
        * Class Coordinator
        * Scheduling Mavens

The deepest set of bullets is a group that can be assigned to give this access.

There are usually 3 levels of checks:
1. The display of something on the special menu - which is controlled by the logic above
2. A separate check when loading the page - SHOULD be exactly the same as #1 - I have regressive tests for this, and consider it a bug when that's not working.
3. Particular capabilities on the page - one role may see something that another does not.  Example - Reviewers vs. Coordinators - both can get the list of bids.  But you have to be a Reviewer to load the detailed bid (and review it) and you have to ALSO have coordinator to change the bid state.  That can also include loading sub pages.  That stuff isn't well documented or easy to dig out, and it's unique to each feature.

### Show Management Dashboard

There's a lot going on here and the level of permission granularity is more complicated than many pages.  Here's what it is:

Right now the role to permission is HARD CODED in the django view - my goal (after the Expo) is to make a flexible system so that the permission & what it does is in the code, but what role gets what permission (and what person gets what role) is configurable via Django Admin.  These permissions are somewhat segmented in the hopes of this being Test Case 1.

"Blanket Roles" are roles that are generally assigned via Django Admin.  They don't align with any one thing (like an Event).  "Per area/event" roles were designed to be achieved by being set as either a Staff Area Lead (Staff Lead), or as a role within in an event (any other role).  It may be possible to get crazy and assign an event role AS a blanket role through the django admin - the code is consistent enough that it will either work, or it won't... but I haven't really designed for that.

The Staff Lead role is rather weird - it's more or less a "Blanket Role" in what it can get to, but I tried to make the navigation be more like an event role.  That means that the button to get to the show dashboard will only show up on the user's landing page if the Staff Lead is working a volunteer shift within a current show.  But they may have access to privileges regardless of which area they are in.  There's a ticket to clean this up later.

<table>
<td>Permission</td><td>Granted to</td><td>Meaning</td>
<tr>
<td>View Permission (view_perm)</td>
<td>Blanket roles: Act Coordinator, Scheduling Mavens,<br>
Per area/event roles: Staff Lead, Stage Manager, Technical Director, Producer</td>
<td>Lets the user load the page.  All act and volunteer info automatically shown.  Can also see act tech info.  Can't change state in any way without more permissions.<br><br>Also this lets any user who sees this page send email - both to Performers & Volunteers, and individual performers and volunteers with permissions as said in the email topics in the special menu above.  Extended Email Individual privileges to include all roles mentioned here.</td>
</tr>
<tr>
<td>Schedule Act Permission (schedule_act_perm)</td>
<td>Blanket roles: Scheduling Mavens,<br>
Per area/event roles: Producer, Stage Manager</td>
<td>User can set the order of the acts.</td>
</tr>
<tr><td>Change Act Tech Permission (change_tech_perm)</td>
<td>Blanket roles: Technical Director, Producer, Stage Manager</td>
<td>Provides the button that lets the user edit act tech info.  A fussy point of engineering - the act tech info edit page must have the same permissions or this won't work.  This ALSO includes the ability to remove an act from a show.  That seemed like a similar echelon of runtime management.</td>
</tr>
<tr>
<td>Cross Show Scope (cross_show_scope)</td>
<td>Blanket roles: Act Coordinator, Scheduling Mavens, Staff Lead</td>
<td>Controls what the user can see in the tabs for the shows - if a role has this permission, they are able to see all shows for the active conference.</td>
</tr>
<tr>
<td>Rebook Permission (rebook_perm)</td>
<td>Blanket roles: Scheduling Mavens, Act Coordinator<br>Per Event roles: Producer</td>
<td>User can assign an act to another show and adjust the casting (section) - ie Featuring, Hosted by... etc.</td>
</tr>
<tr>
<td>Approve Volunteer Permission (approve_volunteers)</td>
<td>Blanket roles: Scheduling Mavens, Act Coordinator, Staff Lead<br>Per Event roles: Producer, Stage Manager, Technical Director</td>
<td>User can approve, waitlist or reject volunteers that have volunteered for show slots.</td>
</tr>
</table>