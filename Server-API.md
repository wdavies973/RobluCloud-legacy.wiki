# Information
All calls to the server should be made using an ```HttpConnection``` with URL parameters.

A Java implementation of this API is available at: https://github.com/wdavies973/RobluCloud-API

General parameter and miscellaneous definitions:
* ```code``` is the unique string used to identify teams, it's a secret code that only team members should use, it determines which team's data should be modified in the requests below.
* ```time``` generally refers to the milliseconds UNIX time stamp of the last successful sync, if the server's internal time stamp is greater than the ```time``` parameter, it will return updated information, otherwise, nothing will be returned. Note: the server will divide every milliseconds time stamp by 1000 to get seconds so it doesn't need to store as big of numbers.
* Parameters should be added to the end of the server's IP address, the official cloud IP address is: ```"http://ec2-13-59-164-241.us-east-2.compute.amazonaws.com/```. See the ```/sync/cloud/API``` in Roblu Scouter to see a working Java implementation of the Roblu Cloud API.
* All ```content``` parameters should contain serialized Java classes compressed with Google Snappy.
* ```auth``` is the unique random string used to identify server admins that have elevated privileges
* Roll: "Master" means the method is primarily used by Roblu Master, "Scouter" means the method is primarily used by Roblu Scouter.

# Teams
* ```GET /teams/getTeam```
    * Parameters: ```code```, ```time``` (ms) (optional), if the ```time``` parameter is included, the team model will only be returned if it has a greater timestamp than the ```time``` parameter.
    * Returns: Team model (```FRC number```, ```active_event_name```, ```last_ui_edit```, ```last_edit```, ```active```, ```form```, ```ui```)
    * Roll: Scouter
* ```GET /teams/isActive```
    * Parameters: ```code```
    * Returns: true if the client should continue to sync with the server
    * Roll: Scouter
* ```GET /teams/regenerateCode```
    * Parameters: ```code```
    * Returns: newly regenerated code for the team
    * Roll: Master
* ```POST /teams/pushForm```
    * Parameters: ```content``` containing serialized, compressed ```RForm``` model
    * Returns: none
    * Roll: Master
* ```POST /teams/pushUI```
    * Parameters: ```content``` containing serialized, compressed ```RUI``` model
    * Returns: none
    * Roll: Master
# Checkouts
* ```POST /checkouts/init```
    * Description: Sets all the parameters to the team model, updates its timestamp, and sets the team model to active
    * Parameters: ```code```, ```number``` (FRC team number), ```active_event_name```, ```form```, ```ui```
    * Roll: Master
* ```GET /checkouts/purge```
    * Description: Tells the server to stop managing the event
    * Parameters: ```code```
    * Roll: Master
* ```POST /checkouts/pushMetaChanges```
    * Parameters: ```code```, ```content``` array of ```RCheckout``` models, with the team variable (scouting data) stripped
    * Returns: none
    * Roll: Scouter & Master
* ```POST /checkouts/pushCheckouts```
    * Parameters: ```code```, ```content``` array of ```RCheckout``` models
    * Returns: none
    * Roll: Scouter
* ```GET /checkouts/pullCheckoutsMeta```
    * Parameters: ```code```, ```time``` (the last successful timestamp pull, so the server knows which checkouts have been updated since the last check-in with the client)
    * Returns: Array checkouts models only with the ```content``` variable removed
    * Roll: Scouter
* ```GET /checkouts/pullCheckouts```
    * Parameters: ```code```, ```time``` (the last successful timestamp pull, so the server knows which checkouts have been updated since the last check-in with the client)
    * Returns: Array checkouts models
    * Roll: Scouter
* ```GET /checkouts/pullCompletedCheckouts```
    * Parameters: ```code```, ```time``` (the last successful timestamp pull, so the server knows which checkouts have been updated since the last check-in with the client)
    * Returns: Array checkouts with status (3, "completed")
    * Roll: Master
# Admin
* ```GET /admin/getTeam```
    * Parameters: ```auth``` (admin auth code), ```code``` or ```ownerEmail``` or ```secret``` or ```number``` (number may not always work, it's dependent on if the team has synced with the server before)
    * Returns: the requested team model
* ```GET /admin/createTeam```
    * Parameters: ```auth```, ```email```, ```secret```, ```official_name```
    * Returns: the newly created team
* ```GET /admin/deleteTeam```
    * Parameters: ```auth```, ```ownerEmail``` or ```official_name```
    * Returns: the deleted team
* ```GET /admin/regenerateCode```
    * Parameters: ```auth```, ```code``` or ```official_name``` or ```ownerEmail```
    * Returns: new team code


    
