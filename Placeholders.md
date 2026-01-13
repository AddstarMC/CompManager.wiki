*Placeholders can vary depending on context. When used on a build server, the placeholders automatically fetch it within the context of that server. When used from the lobby server, placeholders that reference a specific server need a build server specified in the placeholder. Placeholders will mention if they are [G] - Global, [S] - Build server only or [L] - Lobby only*


***


**Criteria [G]**

Returns a specific criteria's name/description for the currently running comp on a server. The index is zero-based (i.e. `%compmanager_criteria_0_description%` returns the *first* criteria's description).

[S] `%compmanager_criteria_<index>_name%`

[S] `%compmanager_criteria_<index>_description%`

[L] `%complobbymanager_criteria_<serverid>_0_name%`

[L] `%complobbymanager_criteria_<serverid>_0_description%`

***