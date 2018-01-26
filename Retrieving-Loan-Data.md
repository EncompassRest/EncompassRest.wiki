There are two ways to retrieve loan data through the Encompass API's. The first is through the pipeline which supports retrieving reporting database fields for several loans and the other is through retrieving loans individually.

## Pipeline
Retrieves the specified reporting database loan fields for multiple loans.

### Examples
#### Retrieve loan data with one API call (may not include all loans in query if dataset is too large)
```C#
var pipeline = await client.Pipeline.ViewPipelineAsync(
    new PipelineParameters(
        new NumericFieldFilter(CanonicalLoanField.LoanAmount, OrdinalFieldMatchType.GreaterThan, 200000M),
        new[] { "Fields.364", "Fields.4002" }));
var retrievedCount = pipeline.Count; // may not include all loans in query if dataset is too large
foreach (var data in pipeline)
{
    var loanGuid = data.LoanGuid;
    var loanNumber = data.Fields["Fields.364"];
    var borrowerLastName = data.Fields["Fields.4002"];
}
```

#### Retrieve loan data through a pipeline cursor
```C#
var cursor = await client.Pipeline.CreateCursorAsync(
    new PipelineParameters(
        new NumericFieldFilter(CanonicalLoanField.LoanAmount, OrdinalFieldMatchType.GreaterThan, 200000M),
        new[] { "Fields.364", "Fields.4002" }));
int? chunkSize = 100; // if set to null, the server will determine the number of loans to return
for (var i = 0; i < cursor.Count;)
{
    var pipeline = await cursor.GetItemsAsync(i, chunkSize);
    var retrievedCount = pipeline.Count; // may not be equal to chunkSize if the dataset is too large
    i += retrievedCount;
    foreach (var data in pipeline)
    {
        var loanGuid = data.LoanGuid;
        var loanNumber = data.Fields["Fields.364"];
        var borrowerLastName = data.Fields["Fields.4002"];
    }
}
```

## Loan Retrieval
Retrieves all the loan data for a single loan.

### Example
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