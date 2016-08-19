JavaScript Share Verification API

JavaScript API for SecretShare

```JavaScript
{
    // 0 when there is no majority
    threshold: int,
    
    // Returned when signatures can be verified
    shares: {
        <key_num>: [shares...],
        ...
    }
    
    // If invalid signature for a share.
    // Error formatting
     invalidShares: [ shares ] 
}
```