This site requires an email service to be setup for proper usage.  For new site configuration we need:
* An SMTP enabled mail service with username password.  A basic service will work but it has to be able to handle app driven email and not just an email client.  These sites will provide a username, password, and host id.  Ideally they also tell you the port number and let you know what will work for TLS/SSL enablement.
* Configure SMTP settings - with Divio, this has to be done as an EMAIL_URL - described here:  https://docs.divio.com/en/latest/reference/coding-sending-email.html
    * For local sites, the settings is already configured to adjust to using logs instead of an email service for easier debugging.
* Configure a cron job as described by [Django Post Office](https://github.com/ui/django-post_office) to regularly send queued mails.  We have never needed more than 1 process, 100 emails per batch (the default).
* (Optional) Configure a cron job for sending the daily schedule email.  If not configured, the email won't go out but nothing else bad happens. (cron job command:  `python manage.py send_daily_schedule`)

In many places, not all, the site uses django post office.

In all cases, the sender is the configured email username, which should be set as DEFAULT_FROM_EMAIL.
In cases where a human is responsible for initiating the email, the "Reply-To" header will be set to the sender's email according to their profile.  

The site is capable of sending the following emails:
 * Send custom email to roles and previous bidders.  Available to specific roles within the system based on their responsibilities.  Options are available in the "Contact" special menu.
    * if DEBUG == TRUE - then the sender receives the email instead of the targeted recipients, to keep testers from accidentally sending test email to real users.  The actual originally targeted email addresses are shown in the messages, however.
 * Mail to individual profile - available in Special-->Manage-->Users - probably to a particular privilege.  Sends an open ended mail to the email address of a specific profile.  
    * if DEBUG == TRUE - same behavior as for roles and bidders - uses the same mechanism.
 * Automated email - for bid state changes (submitted, accepted, etc), and volunteer assignments - a full list is available in Special -> Manage -> Email Templates - for all of these cases.  This includes the timed sending of daily schedules - which happens 1 day before the day the schedule applies to.
    * if DEBUG == TRUE - the email is sent to the first ADMIN in the ADMINS list - because it's not unusual for testing to be with unusual user accounts and not the tester's own account.
 * Contact us - we have a contact form that can be dropped onto any CMS page as a plugin.  This one go to the settings file for USER_CONTACT_RECIPIENT_ADDRESSES - regardless of DEBUG mode, since it can be set explicitly to insiders.

Also - if the user has "STAGE=local" in their env variables, the system will do logging instead of actual sending email.
