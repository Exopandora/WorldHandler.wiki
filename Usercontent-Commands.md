All commands that should be modifiable, executable or visible by the command syntax need to be modeled

```
{
	"name": "", #The root of the command
	"syntax": [
		{
			"name": "", #Placeholder text for the argument
			"type": "", #Type of the argument (See table below for available types)
			"required": true #Whether or not this argument is required in order to complete the command
		}
	],
	"visible": {
		#See widget-states
	}
}
```

Argument types          | Comment
----------------------- | -----------------------------------------------------------------------------------------------------------
byte                    | Default java byte
short                   | Default java short
int                     | Default java integer
float                   | Default java float
double                  | Default java double
long                    | Default java long
boolean                 | Default java boolean
string                  | Default java string
greedy_string           | String that can be read across whitespaces. (usually in quotes)
resource_location       | Minecraft resource location. Example:` namespace:resource`
item_resource_location  | Resource location with attached nbt. Example: `namespace:resource{"nbt":"example"}`
block_resource_location | Item resource location with attached block tag. Example: `namespace:resource[state=example]`
nbt                     | Minecraft data structure. Example: `{"nbt":"example"}`
coordinate_int          | An integer that can either be absolute or relative in a global (prefix: `~`) or local (prefix: `^`) context
coordinate_double       | A double that can either be absolute or relative in a global (prefix: `~`) or local (prefix: `^`) context
target_selector         | Filter for entities. This implementation only supports `@e` with arguments. Example: `@e[type=player]`
player                  | Username of the player that will be automatically set by the system
