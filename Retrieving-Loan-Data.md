There are two ways to retrieve loan data through the Encompass API's. The first is through the pipeline which supports retrieving reporting database fields for several loans and the other is through retrieving loans individually.

## Pipeline
Retrieves the specified reporting database loan fields for multiple loans.

### Examples
#### Retrieve loan data with one API call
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

**Note**: It may not include all loans in query if dataset is too large. You should explicitly specify a higher limit if you expect to exceed the default 1,000 loan limit in your results. The limit can be specified as up to 25,000.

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

**Note**: Ellie Mae limits you to having only 10 active cursors and will prevent you from creating additional ones until other cursors are marked for deletion which only occurs after 5 minutes of inactivity thus if you try to create more than 10 cursors within a 5 minute period you will get an API error. If this is a problem you should use the `ViewPipelineAsync` method instead.

## Loan Retrieval
Retrieves the loan data for a single loan.

### Examples
#### Retrieve loan data through entity properties
```C#
var loan = await client.Loans.GetLoanAsync(loanGuid);
var loanNumber = loan.LoanNumber;
var borrowerLastName = loan.CurrentApplication.Borrower.LastName;
```

#### Retrieve loan data by field id's
```C#
var loan = await client.Loans.GetLoanAsync(loanGuid);
var loanNumber = loan.Fields["364"].ToString();
var borrowerLastName = loan.Fields["4002"].ToString();
```

This will retrieve the entire loan so you may want to specify only the loan entities you need in the `GetLoanAsync` call.

## Loan Field Reader
Retrieves specific fields for a single loan as string values. Retrieving loan fields for a particular borrower pair is not possible through the field reader API.

```C#
// include 'using System.Linq;' at the top of the file
var loanApis = client.Loans.GetLoanApis(loanGuid);
var loanFields = await loanApis.FieldReader.GetLoanFieldValuesAsync("364", "4002");
var loanNumber = loanFields.First(f => f.FieldId == "364").Value;
var borrowerLastName = loanFields.First(f => f.FieldId == "4002").Value;
```