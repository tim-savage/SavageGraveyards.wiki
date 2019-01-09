`/graveyard set <graveyard_name> <attribute> [value]`

Change a Graveyard attribute. Tab completion supported for graveyard name and attribute. Spaces in graveyard name **must** be substituted with an underscore. Configurable attributes:

* name - display name of a graveyard
* location - the location of a graveyard
* enabled - the enabled status of a graveyard ( true | false | default)
* hidden - the hidden status of a graveyard (true | false | default)
* range - the discovery range for a graveyard
* discoverymessage - the custom discovery message for a graveyard
* respawnmessage - the custom respawn message for a graveyard
* safetytime - the custom safety cooldown time (in seconds) for a graveyard
* group - the permission group for a graveyard's permission group. Only players with the permission `group.<group_name>` will have access to the Graveyard.

Required permissions:

`graveyard.set` allows use of the set command<br>
`graveyard.set.<attribute>` allows setting the specified attribute<br>
`graveyard.set.*` includes permission to set all attributes and is a child node of `graveyard.admin`
