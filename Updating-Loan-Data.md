There are two ways to update loan data through the Encompass API's. The first is through the Batch Update process and the other is through updating loans individually.

## Batch Update

The Encompass Lending Platform supports batching multiple loan updates into a single request. Use batching to quickly update the value of one or more fields in a set of loans. It is significantly faster than opening the individual loans and setting the field values.

Keep the following points in mind when working with batch updates:
* Because batch updates can be used to bypass rules, it can only be invoked by a user with Administrator access to the system.
* Triggers associated with the fields will not be invoked.
* Business rules, such as Field Access and Loan Access rules, are ignored. All field values will be updated without regard to the rules in place.
* Calculations are not performed, regardless of whether they are standard Encompass calculations or custom field calculations.

### Example

#### Submit Batch Update Request
```c#
var requestId = await client.BatchUpdate.UpdateLoansAsync(
    new BatchUpdateParameters(
        new DateFieldFilter("Fields.3142", OrdinalFieldMatchType.GreaterThanOrEquals, new DateTime(2018, 1, 1))
            .And(new StringFieldFilter(CanonicalLoanField.LoanProgram, StringFieldMatchType.Contains, "Jumbo")),
        new[] { new FieldValuePair("Fields.CX.ABC", "J") }));
```

#### Check Batch Update Status
```c#
var batchUpdateStatus = await client.BatchUpdate.GetStatusAsync(requestId);
var status = batchUpdateStatus.Status;
var lastModified = batchUpdateStatus.LastModified;
```

## Loan Update

Updates a single loan.

### Example
```c#
var pipeline = await client.Pipeline.ViewPipelineAsync(
    new PipelineParameters(
        new DateFieldFilter("Fields.3142", OrdinalFieldMatchType.GreaterThanOrEquals, new DateTime(2018, 1, 1))
            .And(new StringFieldFilter(CanonicalLoanField.LoanProgram, StringFieldMatchType.Contains, "Jumbo"))));
foreach (var data in pipeline)
{
    await client.Loans.UpdateLoanAsync(
        new Loan(client, data.LoanGuid)
        {
            CustomFields = new[] { new CustomField { FieldName = "CX.ABC", StringValue = "J" } }
        });
}
```