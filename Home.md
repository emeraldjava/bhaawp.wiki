This wiki documents the main featues of the bhaa website and how the bhaawp plugin implement the custom BHAA rules and concepts.

The website is based on a standard wordpress database schema. We use a 'events-manager' plugin to manage our events. We use the 'wp_user' table to represent the BHAA runner. We have a number of wordpress custom post types which allow us to create and edit BHAA races, teams and leagues.

# Pages
This section outlines the wordpress pages that the site currently uses and the shortcodes that are available to each of them

## House
Displays details of a specific company or team.

**Supported shortcodes**
* house_title
* house_sector
* house_runner_table
* house_website_url

# Join
Displays the registration form to new and renewing members using the event manager shortcode with eventId and #_BOOKINGFORM keyword.

**Supported shortcodes**
* [event event=137]#_BOOKINGFORM[/event]




#### Edit the wiki

Use this command to checkout the wiki content

```
git clone	git@github.com:emeraldjava/bhaawp.git
```
