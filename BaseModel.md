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