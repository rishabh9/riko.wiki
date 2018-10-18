## Setting up a Redirect URI
You'll need a web application to receive the token as part of the Upstox's OAuth process.

1. Setup a call back url. Also called redirect url. In example below I am going to use `http://myCallbackUrl:8080/catchit`. Ensure you have configured the same on your Upstox application preferences/settings.
2. Ask for the `code` (from the browser):
```
https://api.upstox.com/index/dialog/authorize?apiKey=yourApiKey&redirect_uri=http://myCallbackUrl:8080/catchit&response_type=code
```
3. Retrieve token
```
curl -u yourApiKey:yourSecret \
-H 'Content-Type: application/json' \
-H 'x-api-key: yourApiKey' \
-d '{"code" : "codeReceivedByCallbackUrl", "grant_type" : "authorization_code", "redirect_uri" : "http://myCallbackUrl:8080/catchit"}' \
-X POST 'https://api.upstox.com/index/oauth/token'
```
Finito!