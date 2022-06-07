
This are the class and prioperty attributes


## Attribute

This is a property attributed used to define how the api datat are translated in model property and how to generate the ´FormGroup´


| Parameter|Type | Description |
| ------ | ------ | ------ |
| `serializedName`|`string`| This is used how to serialize/ deserialize and API property
| `converter`| `PropertyConverter` |This is used if a conversion between the API data and model data is required
| `required`|`boolean`|This will generate a `required` FromControl in FormGroup
|  `defaultValue`|`any`|The defalut value for the FromControl in FormGroup
|  `formSubGroup`| `string`|This will generate a FormGroup under the main FromGroup with the propery
