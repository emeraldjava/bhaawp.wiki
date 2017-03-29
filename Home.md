This wiki documents the main featues of the bhaa website and how the bhaawp plugin implement the custom BHAA rules and concepts.

The website is based on a standard wordpress database schema. We use a 'events-manager' plugin to manage our events. We use the 'wp_user' table to represent the BHAA runner. We have a number of wordpress custom post types which allow us to create and edit BHAA races, teams and leagues.

# Custom Post Types

Allows us to handle common BHAA elements as standard wordpress posts, with custom meta field and actions.

1. [Races](https://github.com/emeraldjava/bhaawp/wiki/Races)
2. [Leagues](https://github.com/emeraldjava/bhaawp/wiki/Leagues)
3. [Houses](https://github.com/emeraldjava/bhaawp/wiki/Houses)

# [Runner](https://github.com/emeraldjava/bhaawp/wiki/Runner)

Each BHAA member is handled as an extended wordpress user.
