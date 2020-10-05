## Session

* POST api/session
  * Logs in a user
* DELETE api/session
  * Logs out user

## Users

* GET api/users/{id}
  * Returns a user and their comics based on id
* POST api/users
  * Signs up a new user
* POST api/users/{id}
  * Creates a new follower table
* DELETE api/users/{id}
  * Deletes a matching follow table

## Issue(s)

* GET api/issues/{keyword}
  * Returns issues based off a keyword
* GET api/issue/{id}
  * Returns a particular issue based on a provided id
* POST api/issue/{id}
  * Creates a UserIssue table associated with a particular issue and user
* DELETE api/issue/{id}
  * Deletes a UserIssue table associated with a particular issue and user

## Review(s)

* GET api/reviews/{id}
  * Returns all of the reviews for a particular issue
* POST api/review/{id}
  * Creates a review for a particular issue attached to a particular user
* DELETES api/review/{id}
  * Deletes a particular review
* PUT api/review/{id}
  * Edits a particular review
