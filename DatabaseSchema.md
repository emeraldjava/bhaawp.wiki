The custom BHAA specific database tables are detailed below

<img src="http://yuml.me/diagram/scruffy/class/[wp_posts%7C+id;+type:event-race-league]-[wp_bhaa_raceresult%7C+id;+race;+runner;+position;+time;+standard;+class]">

# Database Tables

A summary of the bhaa tables used

## RaceResult

* race
* runner
* time
* position
* racenumber
* category
* standard
* postracestandard
* class:RAN | RACE_ORG | PRE_PAID

## TeamResult

Ideally a single row per team result, the ID will be FK linked back to the RaceResult so three runners link to the same team.

* id
* team
* race
* league
* standardtotal
* positiontotal
* leaguepoints
* class
						
## LeagueSummary

Should handle individual and team league. Might be difficult with new team league format.
Same as existing but maintain a summary of the runners league results in a json format.

* id
* participant - the runner or team id
* league
* type
* summary
