Welcome to the bhaawp wiki which will outline various details of the site!

# Pages
This section outlines the wordpress pages that the site currently uses and the shortcodes that are available to each of them

## Runner
Give details of a specific runner

**Supported shortcodes**
* bhaa_runner_name
* bhaa_runner_standard 
* bhaa_runner_status 
* bhaa_runner_company_name 
* bhaa_runner_results 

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

# Photos
Displays flickr albums

**Supported shortcodes**
* wp_flickr_photosets_getphotos

Defining connection types:

1. [[DatabaseSchema]]
1. [[Events]]
1. [[Races]]
1. [[Leagues]]


# User Data

- metadata fields store the name value pairs below
- p2p is used to link a runner to a house (aka company/sector team).

## User Meta Data Fields

	const BHAA_RUNNER_ADDRESS1 = 'bhaa_runner_address1';
	const BHAA_RUNNER_ADDRESS2 = 'bhaa_runner_address2';
	const BHAA_RUNNER_ADDRESS3 = 'bhaa_runner_address3';
	
	const BHAA_RUNNER_FIRSTNAME = 'bhaa_runner_firstname'; - wp
	const BHAA_RUNNER_LASTNAME = 'bhaa_runner_lastname'; - wp
	
	const BHAA_RUNNER_DATEOFBIRTH = 'bhaa_runner_dateofbirth';
	const BHAA_RUNNER_COMPANY = 'bhaa_runner_company'; - hidden
	const BHAA_RUNNER_NEWSLETTER = 'bhaa_runner_newsletter';
	const BHAA_RUNNER_TEXTALERT = 'bhaa_runner_textalert';
	const BHAA_RUNNER_MOBILEPHONE = 'bhaa_runner_mobilephone';
	const BHAA_RUNNER_INSERTDATE = 'bhaa_runner_insertdate';
	const BHAA_RUNNER_DATEOFRENEWAL = 'bhaa_runner_dateofrenewal';
	const BHAA_RUNNER_TERMS_AND_CONDITIONS = 'bhaa_runner_terms_and_conditions';
	