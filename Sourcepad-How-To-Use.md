CoffeeGo Document: https://docs.google.com/spreadsheets/d/1A3uHjYlMlVY4zgikNflsFo-Z7Wh8l4CF9JyPbWHlrOE/edit#gid=0

***staff.csv***

This file contains all the users that are part of the current session. 

The previous_lunches column is supplied by the lunch_roulette algorithm when generating a new session.

The lunchable column just designates if the person is part of the next lunch generation.

**Commands**

    ruby lib/lunch_roulette.rb data/staff.csv

This command will generate the new session given data/staff.csv. This will create 2 files in the output folder: 

1. <digit>_top_<hash>.csv 

Contains the groups of the new session.

2. staff_<digit>_<hash>.csv

Contains the updated staff.csv.

If the genrated groups are ok to the company, overwrite the data/staff.csv with the generated staff_<digit>_<hash>.csv.
