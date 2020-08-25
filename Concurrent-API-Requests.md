Instead of waiting for a single API request to complete before sending your next request you can send multiple requests at once. This can reduce processing time considerably and is a huge advantage of using the API's as opposed to the SDK.

The Encompass API's currently specify a max concurrency limit per Encompass instance. You can find this in the `X-Concurrency-Limit-Limit` header of API responses.

It is therefore recommended to send less than this number of concurrent requests to the Encompass API's. In the example below I use 25 when 30 is max concurrency limit.

### Loan Update Example

```c#
const int maxConcurrency = 25;
// This overrides the max of 2 concurrent requests per domain
ServicePointManager.DefaultConnectionLimit = maxConcurrency;
```

```c#
private async Task BatchUpdateAsync(EncompassRestClient client, string[] loanGuids)
{
    var maxConcurrency = ServicePointManager.DefaultConnectionLimit;
    var tasks = new List<Task>(maxConcurrency);
    for (var i = 0; i < loanGuids.Length; ++i)
    {
        var loanGuid = loanGuids[i];
        var loan = new Loan(client, loanGuid);

        // make updates to loan object

        tasks.Add(client.Loans.UpdateLoanAsync(loan)); // add update request to queue
        if (tasks.Count == maxConcurrency || i == loanGuids.Length - 1)
        {
            await Task.WhenAll(tasks); // send requests
            tasks.Clear();
        }
    }
}
```