In order to support getting and setting properties that are supported in the JSON but aren't currently supported with a .NET property an `ExtensionData` property was added to the base class `ExtensibleObject`.

This `ExtensionData` property is defined as the following.

```c#
public IDictionary<string, object> ExtensionData { get; set; }
```

Suppose a new property was added to the JSON loan object being returned from the API's. If the library isn't updated yet to directly support this new property the consumer of the library can still start using this new property by accessing it via the `ExtensionData` property.

## Example

### JSON
```js
{
  ...,
  "newStringProperty": "abc",
  "newNumericProperty": 123.45,
  "newObjectProperty": {
    "id": "1234"
  },
  "newArrayProperty": [{
      "amount": 9876
    }
  ]
}
```

### Access string property
```c#
if (loan.ExtensionData.TryGetValue("newStringProperty", out object value))
{
    return value?.ToString();
}
```

### Access numeric property
```c#
if (loan.ExtensionData.TryGetValue("newNumericProperty", out object value))
{
    return Convert.ToDecimal(value);
}
```

### Access object property
```c#
if (loan.ExtensionData.TryGetValue("newObjectProperty", out object value) && value is JObject jObject)
{
    return jObject["id"]?.ToString();
}
```

### Access array property
```c#
if (loan.ExtensionData.TryGetValue("newArrayProperty", out object value) && value is JArray jArray && jArray.Count > 0)
{
    return Convert.ToDecimal(jArray[0]?["amount"]);
}
```

Note: Any unsupported properties coming over in the JSON will be contained in the `ExtensionData` property of the object and will be implemented as a Json.NET `JToken` type so you can use any of the features Json.NET has to access them.

The reason the `ExtensionData` property is not defined as an `IDictionary<string, JToken>` is to reduce a direct dependency on Json.NET but also to allow users to set the extension data with raw values or custom objects.