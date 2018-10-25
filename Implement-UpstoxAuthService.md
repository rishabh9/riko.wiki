To ensure that Riko always has access to the latest version of the API credentials and authentication token, you'll need to implement the `UpstoxAuthService` interface. This is required for Riko to function correctly.

```java
public class UpstoxAuthServiceImpl implements UpstoxAuthService {

    @Override
    public ApiCredentials getApiCredentials() {
        // Return the latest ApiCredentials object here
    }

    @Override
    public AccessToken getAccessToken() {
        // Return the latest AccessToken object here
    }
}
```