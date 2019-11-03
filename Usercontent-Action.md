```
"action": {
	"type": "", #See table below for available types
	"attributes": {
		"function": "", #Name of the js function
		"command": 0, #Index of the command inside the json file
		"index": 0, #Argument index
		"value": ""
	}
}
```

Action type  | Description                                                                                            | Required attributes | Optional Attributes
------------ | ------------------------------------------------------------------------------------------------------ | ------------------- | -------------------
open         | Opens the content associated with `value`                                                              | value               | -
set          | Sets the argument `index` of command `command` to `value` or the value provided by the system          | index, command      | value
run          | Runs the command from `value`                                                                          | value               | -
back         | Goes back to the previous content                                                                      | -                   | -
back_to_game | Closes the GUI                                                                                         | -                   | -
js           | Invokes the javascript function `function` (with argument `value`)                                     | function            | value
