
## GridLayout
This is the property atribute used to generate the GenericTableComponent columns

| Parameter|Type | Description |
| ------ | ------ | ------ |
| `translateKey`|`string`|Translation key
| `width`| <code>number &#124; null</code> |The column width
| `grow`| <code>0 &#124; 1 = 0<code>|Set the flex-grow to 0 or 1 
| `shrink`|<code>0 &#124; 1 = 0<code>|Set the flex-shrinkto 0 or 1
| `subProperty`| <code>string  &#124; null</code>|Used when you want to display a subProperty
| `formating`| [GridLayoutFormat](https://github.com/rosoftlab/rsl-workspace/wiki/GridLayoutFormat) = GridLayoutFormat.none|Formating of the cell
| `format`| `string=''`|Used for formating usning the formating parameter
| `order`| `number = 0`|This will generate a FormGroup under the main FromGroup with the propery
| `textAlign`|[CellTextAlign](https://github.com/rosoftlab/rsl-workspace/wiki/CellTextAlign) = CellTextAlign.left|Set the style.text-align

