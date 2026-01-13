*Placeholders can vary depending on context. When used on a build server, the placeholders automatically fetch it within the context of that server. When used from the lobby server, placeholders that reference a specific server need a build server specified in the placeholder. Placeholders will mention if they are [G] - Global, [S] - Build server only or [L] - Lobby only*


***


**Criteria [G]**

Returns a specific criteria's name/description for the currently running comp on a server. The index is zero-based (i.e. `%compmanager_criteria_0_description%` returns the *first* criteria's description).

[S] `%compmanager_criteria_<index>_name%`

[S] `%compmanager_criteria_<index>_description%`

[L] `%complobbymanager_criteria_<serverid>_0_name%`

[L] `%complobbymanager_criteria_<serverid>_0_description%`

***

**Time Until [G]**

Returns the time until the competition starts, finishes or voting finishes in a human readable way (i.e. `5m 20s`). When it reaches zero, it returns `0s`. It's recommended to check the state/fullstatus of a server and conditionally display the most relevant placeholder.

[S] `%compmanager_timeuntilstart%`

[S] `%compmanager_timeuntilend%`

[S] `%compmanager_timeuntilvoteend%`

[L] `%complobbymanager_timeuntilstart_<serverid>%`

[L] `%complobbymanager_timeuntilend_<serverid>%`

[L] `%complobbymanager_timeuntilvoteend_<serverid>%`

***