This is the base model that all models inherited 

## Methods

| Method| Parameters|Returns| Description |
| ------ | ------ |------ |------ |
| `save`| <code> params?: any &#124; headers?: HttpHeaders &#124; customUrl?: string &#124;customBody?: any </code>| `Observable<this>`|This method do a post the api
| `patch`| <code>origModel: this &#124; params?: any &#124; headers?: HttpHeaders &#124; customUrl?: string</code> |`Observable<this>`|This method is doing a patch on the server 
| `replace`|  <code> params?: any &#124; headers?: HttpHeaders &#124; customUrl?: string &#124;customBody?: any </code> |`Observable<this>`|This method is doing a replace on the server 
|  `getFromGroup`|<code>fb: FormBuilder</code> |`FormGroup`|Generate a formgroup based on the [`Attribute`](https://github.com/rosoftlab/rsl-workspace/wiki/Model-attributes#attribute) decoartor of the properties from the model
|  `getGridLayout`| <code>N/A</code>|`GridLayoutModel[]`|Get the grid layout based on the `GridLayout` decoartor of the properties from the model
|  `getCellClass`| <code>property: string</code>|`string`|Retruns a cell calss used in tables for a specific property. By default is string empty
