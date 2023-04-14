There is a built in article publication system for posting HTML pages as news articles.  It's custom code built into the site.

# Display to the Public

When an article is published, it's available to anyone - logged in or not, privileged or not.  It's 100% public.

The articles are visible in the following ways:
* **User Home Page** (/gbe) - all logged in users see a list of news articles on the left hand side of their home page (ie, dashboard) view.  It will show up to 4 articles, and if there are more, there is a "more..." link.  If there are no published articles, there's a note saying there's no news.

![Screen Shot 2023-04-14 at 10 27 39 AM](https://user-images.githubusercontent.com/4542707/232072802-4982c0ab-3489-445f-a7c7-6aa0ef43c5dc.png)

* **CMS Plug in** - the list of news articles can be put on any Django CMS controlled page, with a custom plugin.  It's in the page editor, in the "GBE Plugins" area.  The plugin will let you pick how many news articles to give before providing the "more..." link (only if there are more articles than that)

![Screen Shot 2023-04-14 at 10 31 14 AM](https://user-images.githubusercontent.com/4542707/232074037-866c4ede-e056-4ef5-a351-a8d470b871e7.png)

* **News Page** (/news/list) - a flat page of all articles.  This is what the "more..." link takes the user to, and it shows all published articles.  It can also be linked to any menu or other link.

* **Individual Articles** (/news/view/<_slug_>) - any article can be statically referenced by its slug (so if the slug changes, the link is broken).  For any non-admin, this can only be the published articles.  Unpublished article access gives a 404 error.

Lists show the summary (if one is available), which is limited in size, but optional.  Content can only be seen when the article is viewed on it's own page.

# Publication Logic

An article has three publication settings:
* Never available - totally unpublished
* Available now - published right now
* Available after "Publish Date" - will be published on the Publish Date, before that date, not available to public users

When an article counts as published, the news article lists are sorted by reverse order publish date.  Meaning the most recently published article is shown at the top of the list, and the oldest is at the bottom.  Publish date order is two factors:
* first - the date of publication if the "Publish Date" and the available after settings are set
* updated date - the date of the most recent update - if the publish date/available after settings are NOT set.

That means that:
- on an available now article, if you edit it, it bumps up to the top of the list.  If that's not what you want, set a publication date in the past to fix it in the list.
- on an article with a publication date, editing it does nothing... it stays with the publication date as the date for the sort order.  If that's not what you want, after it's gone public, set it to "available now" and it'll defer back to the updated date.

# Author Logic

Each article has an author (aka creator).  The author is whoever created the article in the first place.  Any subsequent editors are not tracked, and an article can have exactly 1 author.  This is all custom code, and can be changed, I just wanted to keep it simple.

This logic is invisible to users - when they edit/create an article, there is no setting for "creator". However, an Admin can go to "/admin/gbe/article/" and pick the article and change the creator to ANY user with a profile.  

# Management

The Special Menu offers access to all users who can send email - which is nearly everyone.... but see the Special Privileges section for the lists.

It's Special -> Manage -> News Articles.

It's a fairly simple tool.  A list of all current articles, with publication status, date, author, title, slug, summary, and management buttons.  All users have all access to each other's work, there's no segmentation of privileges.  Delete is really "delete" - there's no copy preserved other than in database backups.  It does have an "are you sure?" modal.

The "View" option shows what users will see, but uses a URL that isn't accessible to regular users.  To get that URL, publish the article, and then view it through a public list.  I had to hack this this way to give non-Admins access to view an article before it was published.  When viewing articles through the manage list, any unpublished article shows with a little warning note to remind users it's not public.