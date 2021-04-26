## The API
The URL needed to call the API is:

https://dmwxjh34he.execute-api.us-east-1.amazonaws.com/dev/EZAFunc/assignments/

[assignment_id] - This refers to the id of the assignment.


## How to search for an individual assignment

If you wanted to bring up the data for assignment_id 1, use the API call:

https://dmwxjh34he.execute-api.us-east-1.amazonaws.com/dev/EZAFunc/assignments/1/


## Searching for all assignments

Replace the [assignment_id] field with null instead

https://dmwxjh34he.execute-api.us-east-1.amazonaws.com/dev/EZAFunc/assignments/null

This will return all results for assignment.


## API adjustments needed

Need API to be searchable by assignment grade and assignment name.

Example of API:
https://github.com/Cascadia-Connections/orca-stars/wiki/the-OrcaStars-Web-Application-API
