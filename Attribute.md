## Attribute

This is a property attribute used to define how the api datat are translated in model property and how to generate the FormGroup


| Parameter|Type | Description |
| ------ | ------ | ------ |
| `serializedName`|`string`| This is used how to serialize/ deserialize and API property
| `converter`| [PropertyConverter](https://github.com/rosoftlab/rsl-workspace/wiki/Converters) |This is used if a conversion between the API data and model data is required
| `required`|`boolean`|This will generate a `required` FromControl in FormGroup
|  `defaultValue`|`any`|The defalut value for the FromControl in FormGroup
|  `formSubGroup`| `string`|This will generate a FormGroup under the main FromGroup with the propery

### Examples
```ts
export class Contract extends BaseModel {
    @Attribute({ serializedName: 'id' })
    id!: string;

    @Attribute({ serializedName: 'contractNo', required: true })
    contractNo: string;

    @Attribute({ serializedName: 'responsableId', required: true, formSubGroup: 'step1' })
    responsableId: string

    @Attribute({ serializedName: 'responsableUser' })
    responsable: User

    @Attribute({ serializedName: 'approvedById', required: true, formSubGroup: 'step1' })
    approvedById: string

    @Attribute({ serializedName: 'responsableUser' })
    responsable: User

    @Attribute({ serializedName: 'status',defaultValue:'new' })
    status: User
}

```

In this example the method ´getFromGroup´ from BaseModel will generate the folowing FormGroup
```ts
FormGroup({
    id: [{''}],
    contractNo: [{'', Validators.required)}],
    responsable: [{''}],
    status: [{'new'}],
    step1: new FormGroup({
      responsableId:[{'', Validators.required)}]
      approvedById:[{'', Validators.required)}]
    })
  });
```


