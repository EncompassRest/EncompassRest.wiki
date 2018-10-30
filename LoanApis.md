APIs specific to a loan are exposed through the `LoanApis` class. Some of these include the loan documents, attachments, custom data objects, associates, milestones, and conditions APIs. There are two ways of getting a `LoanApis` object. The first is using the `Loan.LoanApis` property like so.

```c#
var loanApis = loan.LoanApis;
```

Note, the `Loan` object must first be initialized with a client and loan id. This is done automatically when retrieving the `Loan` object from the APIs, after a loan creation or update call to the APIs, or when using the `Loan` update constructor.

The second way is a call to the `Loans.GetLoanApis` method like so.

```c#
var loanApis = client.Loans.GetLoanApis("loanId");
```

This allows you to make loan API calls without having to first retrieve the loan as you would with the SDK.