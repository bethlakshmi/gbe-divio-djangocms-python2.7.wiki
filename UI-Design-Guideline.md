Heuristics for how we use UI.  Definitely a work in progress.

# Styling

* When possible, use bootstrap for spacing, alignment, and other layout stuff. 
* If needed - use css in the static/styles folder to control particular layout.  Base.css is the default, but there are special pages for specific areas.
* For color, and pixel sizes connected to color (for example the border style which takes both width and color) - use the themes system.  Manually create a new style selector, property and then set the theme's value.  This is very manual.  Make sure that ALL working styles have a setting (value) sorted here.
* some theme styles are marked hidden - because they enforce something that is otherwise weird, and are not seen as useful to have as user settings.

# Icons

We have a number icon systems going right now.  The main goal is NOT to introduce another - preferably to minimize the sizes, and reduce their impact on load timing.  Here's what we do now as of GBE-390

- Font Awesome - 5.3.1 - is used for all icons on all buttons on working pages.  It's used on some but not all buttons on show displays.
- Simple Line icons - is used particularly for the icon displays on regular performers in shows, and as configurable icons on ticket display on the purchase tickets page.  These have a slightly slicker, but simple look that is nice in a marketing display.
- Iconify - provides specifically the Venmo icon, and nothing else.  It would be nice to either expand or get rid of it, but haven't found any of our current icons providing a Venmo icon.
- Bootstrap Icons - 1.10.2 - specifically used in Purchase Tickets to give an alternative to simple line icons

The Font Awesome set is included on ALL pages since it's used so frequently.  Long term, it may be useful to work on the recommended way of including it - building a very small set of the icons we actually use, and then making a package just for us.