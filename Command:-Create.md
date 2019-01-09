/graveyard create &lt;graveyard name&gt;

Creates a new graveyard at player's current location, including facing direction, with given name.

The typed name may include all alphanumeric characters, including spaces. Underscore characters will be converted to spaces. Text formatting and color codes are also permitted, and will be used when the graveyard name is displayed in messages.

Required permission: graveyard.create (child node of graveyard.admin)

Allow overwriting existing graveyards: graveyard.overwrite (not a child node of  of graveyard.admin, needs to be set explicitly)