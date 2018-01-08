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