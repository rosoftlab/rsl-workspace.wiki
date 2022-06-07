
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
| `order`| `number = 0`|Order of the column in table
| `textAlign`|[CellTextAlign](https://github.com/rosoftlab/rsl-workspace/wiki/CellTextAlign) = CellTextAlign.left|Set the style.text-align



### Examples
```ts
export class Contract extends BaseModel {
    @Attribute({ serializedName: 'id' })
    id!: string;

    @GridLayout('Contract.ContractNo', 200, 0, 1, null, GridLayoutFormat.none, null, 1)
    @Attribute({ serializedName: 'contractNo', required: true })
    contractNo: string;

    @Attribute({ serializedName: 'responsableId', required: true, formSubGroup: 'step1' })
    responsableId: string

    @GridLayout('User.FirstName', 200, 0, 1, 'FirstName', GridLayoutFormat.none, null, 2)
    @GridLayout('User.LastName', 200, 0, 1, 'LastName', GridLayoutFormat.none, null, 3)
    @Attribute({ serializedName: 'responsableUser' })
    responsable: User

    @Attribute({ serializedName: 'approvedById', required: true, formSubGroup: 'step1' })
    approvedById: string

    @GridLayout('Order.Expected Date', 200, 0, 1, null, GridLayoutFormat.date, 'mediumDate',4)
    @Attribute({ serializedName: 'date' })
    date: Date;

    @Attribute({ serializedName: 'status',defaultValue:'new' })
    status: string

    getCellClass(property: string) {
        if (property === 'status') {
            switch (this.status.toLocaleLowerCase()) {
                case 'paid':
                    return "cell-status-green";
                case 'unpaid':
                case 'on penalities':
                    return "cell-status-red";
            }
        }
        return "";
    }
}
```
