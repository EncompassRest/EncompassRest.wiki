### Field ID Support

If you were like me, when you discovered that you'd no longer be able to reference fields by their field id but only by their loan entity property you were deeply disappointed. For years we've been building applications with references to fields by field id's and suddenly we're supposed to switch over to these loan entity properties. For some small very specific applications that may make a lot of sense as you gain type safety but for most of our generic applications which have field id's baked into their configuration files or coming over in an http request this simply wouldn't work for us.

With the release of 0.4.0, `EncompassRest` has finally added field id support back! It was already there for batch updates but not for regular loan updates. Let's see what it looks like to set the value of a field by it's field id.

##### Set field value

```c#
loan.Fields["1887"].Value = DateTime.Today;
```

That looks familiar with how things are done using the SDK. How about reading a field's value.

##### Get field value

```c#
object rawLoanTypeValue = loan.Fields["1172"].Value;
DateTime? docSignDate = loan.Fields["1887"].ToDateTime();
string loanNumber = loan.Fields["364"].ToString();
decimal? loanAmount = loan.Fields["2"].ToDecimal();
int? numberOfUnits = loan.Fields["16"].ToInt32();
bool? borrCoBorrMarried = loan.Fields["100"].ToBoolean();
```

That's mostly the same as the SDK, just adding `ToBoolean` and using the proper `.NET` names with `ToDateTime` and `ToInt32` instead of `ToDate` and `ToInt` respectively. Also, the method's return nullable versions of the types instead of using the type's default values when it's empty.

Here're a few other things you can do.

##### Lock/Unlock field

```c#
loan.Fields["1887"].Locked = true;
```

##### Check is empty

```c#
bool isEmpty = loan.Fields["1887"].IsEmpty; // Now a property
```

##### Get field description

```c#
string description = loan.Fields["1887"].Descriptor.Description;
```

##### Get field options

```c#
ReadOnlyCollection<FieldOption> options = loan.Fields["1172"].Descriptor.Options;
```

##### Check is read only

```c#
bool isReadOnly = loan.Fields["1887"].ReadOnly;
```

##### Get value type

```c#
LoanFieldValueType valueType = loan.Fields["1887"].Descriptor.ValueType;
```

Custom fields and virtual fields are also supported.

#### Borrower Pair Field Support

Borrower pair field support is enabled by appending a # sign and the borrower pair number to the field id. The below will update the 2nd borrower pair's borrower first name to "Joe".

```c#
loan.Fields["4000#2"].Value = "Joe";
```

### How does it work

`EncompassRest` uses mapping files generated from the loan schema which map field id's to their model paths. It then uses these model paths to get and set values to their respective loan entity properties. In addition to traditional field id's, it also supports all field patterns such as `HUD0112`.

The loan field mappings can be found at [LoanFields.json](https://github.com/EncompassRest/EncompassRest/blob/master/src/EncompassRest/LoanFields.json), [LoanFieldPatterns.json](https://github.com/EncompassRest/EncompassRest/blob/master/src/EncompassRest/LoanFieldPatterns.json), [VirtualFields.json](https://github.com/EncompassRest/EncompassRest/blob/master/src/EncompassRest/VirtualFields.json), and [VirtualFieldPatterns.json](https://github.com/EncompassRest/EncompassRest/blob/master/src/EncompassRest/VirtualFieldPatterns.json). These mapping files are embedded in the library so you don't need to include them separately.

If you need to add or change a field mapping you can do so with the `LoanFieldDescriptors.FieldMappings` and `LoanFieldDescriptors.FieldPatternMappings` **static** properties. The model paths use the same syntax as the `FieldLockData` uses in order to support locking fields.