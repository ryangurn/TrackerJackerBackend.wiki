# Server Docs

## Requirements

The backend for TrackerJacker needs to support the linked [goals](../Goals.md). Lets go through each server related goal and break down the requirements.

### Server Side Scoring

In order to properly support fully server side scoring we will need to a way to know what rules to check using the client. Lets define what that means:

* Multiple **competition** support
* Multiple **image** support (a competition can have more than one image)
* Team support (competitors can work together)

As for the image requirements, we will want to ensure that images have a number of predefined **rules** (similar to SonarQube issue rules) that can be used to define **checks** that are run against a specific image. These **rules** are built-in and predefined checks that the server will need in order to properly instruct the client what information to pull. 

**Checks** should have an associated score that can be negative and catch bad behaviors. 

Once the client has done its magic, we will need to have some mechanism for storing the raw data sent back. Scoring should take place asynchronously to ensure competitors do not have to wait for processing. Once compute is ready, the raw data should be processed to evaulate truthiness. 

### Simple Web Interface

#### Basic Team Support

A competitor should be able to create an account and work as a team with other people, the scores for the entire team should apply to all competitors in that team.

The team (even if just a single person) should be able to register and see required competition information.

#### Basic Score Board

Competitors will want/need to get feedback as they work and make changes, this allows for competitors to make changes and learn in a closed sort of feedback loop. The score board should enumerate **images** and the various **checks** that need to run, until the check has been passed, its details should be masked. Once the competitor/team passes the **check**, more information should be presented to explain the rationale behind the passed check.

The scoreboard should also be able to give **hints** for **checks** with a negative score to nudge the competitors in the correct direction. 

### Simple Admin Interface

There should be a simple admin interface that allows for configuring the required information for scoring. This should be accomplished via laravel nova so that there is no effort put in on the interface design but more-so put into 



