# Teams
* ```GET /teams/getTeam```
    * Parameters: ```code```, ```time``` (ms) (optional), if the ```time``` parameter is included, the team model will only be returned if it has a greater timestamp than the ```time``` parameter.
    * Returns: Team model (```FRC number```, ```active_event_name```, ```last_ui_edit```, ```last_edit```, ```active```, ```form```, ```ui```)
* ```GET /teams/isActive```
    * Parameters: ```code```
    * Returns: true if the client should continue to sync with the server
* ```GET /teams/regenerateCode```
    * Parameters: ```code```
    * Returns: newly regenerated code for the team
* ```POST /teams/pushForm```
    * Parameters: ```string``` containing serialized, compressed ```RForm``` model
    * Returns: none
* ```POST /teams/pushUI```
    * Parameters: ```string``` containing serialized, compressed ```RUI``` model
    * Returns: none
# Checkouts
* ```POST /teams/init```
    * Description: Sets all the parameters to the team model, updates its timestamp, and sets the team model to active
    * Parameters: ```code```, ```number``` (FRC team number), ```active_event_name```, ```form```, ```ui```
    * For roll: Roblu Master
* ```GET /teams/purge```
    * Description: Tells the server to stop managing the event
    * Parameters: ```code```
* ```POST /checkouts/pushMetaChanges```
    * Parameters: ```code```, ```id``` (checkout's id to modify), ```status``` (status integer), ```nameTag```, ```time``` will be updated automatically
    * Returns: none
* ```GET /checkouts/pullCheckoutsMeta```
    * Parameters: ```code```, ```time``` (the last successful timestamp pull, so the server knows which checkouts have been updated since the last check-in with the client)
    * Returns: Array checkouts models only with the ```content``` variable removed
* ```POST /checkouts/pushCheckouts```
    * Parameters: ```code```, ```status```, ```nameTag```, ```time```, ```content```
    * Returns: none
* ```GET /checkouts/pullCheckouts```
    * Parameters: ```code```, ```time``` (the last successful timestamp pull, so the server knows which checkouts have been updated since the last check-in with the client)
    * Returns: Array checkouts models
* ```GET /checkouts/pullCompletedCheckouts```
    * Parameters: ```code```, ```time``` (the last successful timestamp pull, so the server knows which checkouts have been updated since the last check-in with the client)
    * Returns: Array checkouts with status (3, "completed")


    
