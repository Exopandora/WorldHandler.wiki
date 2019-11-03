```
"type": "", #See table below for available types
"dimensions": {
	#See dimensions
},
"attributes": {
	"id": "",
	"length": 1,
	"items": [
		{
			"id": "",
			"translation": "" #Translation key or string value
		}
	]
}
```

Element type | Description                                                                                                  | Required attributes | Optional Attributes
------------ | ------------------------------------------------------------------------------------------------------------ | ------------------- | -------------------
page_list    | Creates column of buttons with `length` options to choose from and two buttons for navigating left and right | id, length, items   | -
