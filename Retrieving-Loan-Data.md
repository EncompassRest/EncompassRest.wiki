There are two ways to retrieve loan data through the Encompass API's. The first is through the pipeline which supports retrieving reporting database fields for several loans and the other is through retrieving loans individually.

## Pipeline Examples

### Retrieve as much loan data as the server will allow in one API call
```C#
const string loanNumberField = "Fields.364";
const string borrowerLastNameField = "Fields.4002";
var pipeline = await client.Pipeline.ViewPipelineAsync(
    new PipelineParameters(
        new NumericFieldFilter(CanonicalLoanField.LoanAmount, OrdinalFieldMatchType.GreaterThan, 200000M),
        new[] { loanNumberField, borrowerLastNameField }));
var retrievedCount = pipeline.Count;
foreach (var data in pipeline)
{
    var loanGuid = data.LoanGuid;
    var loanNumber = data.Fields[loanNumberField];
    var borrowerLastName = data.Fields[borrowerLastNameField];
}
```

### Retrieve loan data through a cursor
```C#
const string loanNumberField = "Fields.364";
const string borrowerLastNameField = "Fields.4002";
var cursor = await client.Pipeline.CreateCursorAsync(
    new PipelineParameters(
        new NumericFieldFilter(CanonicalLoanField.LoanAmount, OrdinalFieldMatchType.GreaterThan, 200000M),
        new[] { loanNumberField, borrowerLastNameField }));
int? chunkSize = 100; // if this is set to null, the server will determine the number of loans to return
for (var i = 0; i < cursor.Count;)
{
    var pipeline = await cursor.GetItemsAsync(i, chunkSize);
    var retrievedCount = pipeline.Count; // Note, it may not be equal to chunkSize if the dataset is too large
    i += retrievedCount;
    foreach (var data in pipeline)
    {
        var loanGuid = data.LoanGuid;
        var loanNumber = data.Fields[loanNumberField];
        var borrowerLastName = data.Fields[borrowerLastNameField];
    }
}
```

## Loan Example

```C#
var pipeline = await client.Pipeline.ViewPipelineAsync(
    new PipelineParameters(
        new NumericFieldFilter(CanonicalLoanField.LoanAmount, OrdinalFieldMatchType.GreaterThan, 200000M)));
foreach (var data in pipeline)
{
    var loanGuid = data.LoanGuid;
    var loan = await client.Loans.GetLoanAsync(loanGuid);
    var loanNumber = loan.LoanNumber;
    var borrowerLastName = loan.CurrentApplication.Borrower.LastName;
}
```

This will retrieve the entire loan so you may want to specify only the loan entities you need in the `GetLoanAsync` call.