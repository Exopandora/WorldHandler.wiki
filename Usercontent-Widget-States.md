There are two widget states: `visible` and `enabled`  
This structure is optional.

```
"visible": {
	"type": "",
	"bool": true
	"function": "" #Name of the js function
}
```

State type | Description                                                       | Required attributes | Optional Attributes
---------- | ----------------------------------------------------------------- | ------------------- | -------------------
bool       | The state will be determined by the value of the `bool` attribute | bool                | -
js         | Invokes the javascript function `function` and uses the result    | function            | -
