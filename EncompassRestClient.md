# EncompassRestClient

Used to create and manage the connection to The Encompass Rest API, and the associated functionality.

## Prototypes
```c#
public static async Task<EncompassRestClient> CreateFromUserCredentialsAsync(string clientId, string clientSecret, string instanceId, string userId, string password, TokenExpirationHandling tokenExpirationHandling, CancellationToken cancellationToken = default);
public static async Task<EncompassRestClient> CreateFromAuthorizationCodeAsync(string clientId, string clientSecret, string redirectUri, string authorizationCode, CancellationToken cancellationToken = default);
public static EncompassRestClient CreateFromAccessToken(string clientId, string clientSecret, string accessToken, string tokenType = "Bearer");
```

## Properties
```c#
public AccessToken AccessToken;
public TokenExpirationHandling TokenExpirationHandling;
public TimeSpan Timeout;
public Loans.Loans Loans;
public Schema.Schema Schema;
public Webhook.Webhook Webhook;
public Pipeline Pipeline;
public BatchUpdate BatchUpdate;
public BorrowerContacts BorrowerContacts;
public BusinessContacts BusinessContacts;
//public ResourceLocks ResourceLocks;
public GlobalCustomDataObjects GlobalCustomDataObjects;
public Users.Users Users;
```

## Information

```TokenExpirationHandling``` is an Enum that will allow the client to store the users credentials and automatically reconnect to the API when the ```AuthenticationToken``` Expires