# Competition Model

## Fields

### Base

* id
  * Unique identifier for the competition
* uuid
  * Unique identifier for the competition that is safe to display to the end user.

* name (varchar(255))
  * The name of the competition
* description (text)
  * A short-ish description of the competition that can be displayed to the competitors.
* allow_teams (bool)
  * Determines if multi-user teams are allowed, if false only personal team (meaning single player).

### Calculated 

* total_score (integer)
  * The total number of points that can be achieved across all images within the competition.
* total_teams (integer)
  * The total number of teams across the entire competition
* total_competitors (integer)
  * The total number of competitors participating in the competition

### Keys

* PK - id

## Notes

