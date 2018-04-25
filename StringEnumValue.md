Many Encompass string fields specify a list of allowed values the field can take on. Instead of forcing users to specify the exact string value which often differs from the displayed text we have added to EncompassRest the `StringEnumValue<TEnum>` type.

The `StringEnumValue<TEnum>` type is essentially a string wrapper type that is also implicitly convertible to and from a string or the specified `TEnum` type argument. What this means is that a `StringEnumValue<TEnum>` property can be set either by a string value or an enum value. The unit test below shows this with `Loan`'s `StringEnumValue<Channel> Channel` property.

#### Getting and Setting a `StringEnumValue<TEnum>` property
```c#
var loan = new Loan();
loan.Channel = Channel.BankedRetail; // implicit conversion from Channel?
Assert.IsTrue("Banked - Retail" == loan.Channel.Value);
Assert.IsTrue("Banked - Retail" == loan.Channel); // implicit conversion to string
Assert.IsTrue(Channel.BankedRetail == loan.Channel.EnumValue);
Assert.IsTrue(Channel.BankedRetail == loan.Channel); // implicit conversion to Channel?

loan.Channel = "Banked - Wholesale"; // implicit conversion from string
Assert.IsTrue("Banked - Wholesale" == loan.Channel.Value);
Assert.IsTrue("Banked - Wholesale" == loan.Channel); // implicit conversion to string
Assert.IsTrue(Channel.BankedWholesale == loan.Channel.EnumValue);
Assert.IsTrue(Channel.BankedWholesale == loan.Channel); // implicit conversion to Channel?
```

It even supports string values that are not in the current list of options in case the enum doesn't contain all available options. In this case the object's enum value is `null` as it's not a value contained in the enum. You can see this in the unit test below.

#### Getting and Setting a `StringEnumValue<TEnum>` property to an option not in enum
```c#
loan.Channel = "Future option"; // implicit conversion from string
Assert.IsTrue("Future option" == loan.Channel.Value);
Assert.IsTrue("Future option" == loan.Channel); // implicit conversion to string
Assert.IsTrue(null == loan.Channel.EnumValue);
Assert.IsTrue((Channel?)null == loan.Channel); // implicit conversion to Channel?
```