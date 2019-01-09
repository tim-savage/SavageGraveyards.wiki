`/graveyard create <graveyard name>`

Creates a new graveyard at player's current location, including facing direction, with given name.

The typed name may include all alphanumeric characters, including spaces. Underscore characters will be converted to spaces. Text formatting and color codes are also permitted, and will be used when the graveyard name is displayed in messages.

Required permission:<br>
`graveyard.create` (child node of graveyard.admin)<br>
`graveyard.overwrite` Allow overwriting existing graveyards. (not a child node of `graveyard.admin`, must be set explicitly for player; allowed by op)