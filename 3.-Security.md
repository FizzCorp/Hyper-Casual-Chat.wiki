## Resource Owner

All resources in the Fizz platform are owned by an application. Each application is authorized to access its own resources only and cross-application resource sharing is not allowed.

## Auth Grants

Fizz can only authenticate and authorize applications. Each application is supplied an Id and a secret which can be used to authorize the application. Since the platform cannot authenticate or authorize users, the application must grant users rights to its resources (scoped to that user).

## User Sessions

To grant user access to resources (owned by the application) a user session must be generated. To generate a user session the application must authenticate itself.

## Application Authentication
Authentication is performed by generating a signature of the request body using the application secret. The secret is used to compute an HMAC-SHA256 (base64 encoded) digest of the raw body of the request. It is expected that the digest is supplied in the Authorization header with the keyword HMAC-SHA256.

```csharp
private string GenerateHmac(string json, string secretKey)
{
    var encoding = new System.Text.UTF8Encoding();
    var body = encoding.GetBytes(json);
    var key = encoding.GetBytes(secretKey);
    
    using (var encoder = new HMACSHA256(key))
    {
        byte[] hashmessage = encoder.ComputeHash(body);
        return System.Convert.ToBase64String(hashmessage);
    }
}

digest = GenerateHmac(requestBody, appSecret)

//Set authorization header to "HMAC-SHA256 digest" when sending request
```

## Client Authentication Integration

A signature-based authentication mechanism allows user sessions to be generated from the application client as well. A signature-based authentication protects against a MITM attack (by not sending the credentials over the wire). It is however recommended that the user sessions are generated from the application server for higher security. Please keep in mind that the Id and secret give access to all resources owned by the application and cannot be changed once generated.