# Round Model

## Fields

### Base

* id
* uuid
* competition_id
* number (integer)
  * An auto incrementing number for the round. First round is 1, second is 2, .... 

* level (string)
  * Backed enum that stores levels that can be used when Tiered Rounds are enabled.

* start_date (date)
  * The date when scoring will start, before this date nothing will be scored. 
  * We will open the round at midnight UTC on the start date.
  * **Future: **any teams with data sent before this date should trigger a flag for admin's to review. This can indicate a team is attempting to get into the images before they are allowed.
* end_date (date)
  * The date when scoring will finish, after this date nothing will be scored.
  * We will close the round at midnight UTC on the end date.
* active_override (bool)
  * There might be a need to force a round to be active, outside the normal start and end_date. This override will be provided for admin support to "activate" a round without modifying the dates.


### Calculated

* total_score (integer)
  * The total number of points that can be achieved across all images within this specific round.
* total_teams (integer)
  * The total number of teams across this specific round
* total_competitors (integer)
  * The total number of competitors participating in this specific round of the competition.
* active (bool)
  * active_override || start_date <= current_date <= end_date

### Keys

* PK - id
* FK - competition_id > competitions,id

## Notes

In the future we will want to implement **tiered** rounds, meaning that each round only a subset of the competitors move on to the next round. 