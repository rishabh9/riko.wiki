## Login Overview
Upstox's login process is a two-step process ([OAuth](https://upstox.com/developer/api/v1/docs/?shell#authorization)) where:
1. You need access to a browser to log into Upstox and authorize your _app_.
2. You then need to generate an _Access Token_, which is used to authenticate every API request you make to Upstox.

To complete step #2 you'll need an application that is capable of receiving web requests. So, we will start with the set-up for step #2, so that when we begin with login, we would have everything in place.

To make your life easier, there is a demo project available that you can download and run. It is available [here](https://github.com/rishabh9/riko-starter).

## 1. Setting up a Redirect URI
If you are using the _riko-starter_ demo project, then you have everything in place. For those who don't have, follow on:

Create a web application _(outside the scope of this tutorial)_ and add an endpoint to your web application that accepts `GET` requests with a parameter named `code`. 
   The example below shows how it is done in a _SpringMVC_ based web application
```java
@RequestMapping(value = "/callback", method = GET)
public ModelAndView callback(@RequestParam(required = false) String code)
        throws Exception {
    log.info("Received code from Upstox - {}", code);
    ...
}
```
Thus we have an endpoint `/callback` that accepts `GET` requests and a parameter `code`. So, if you are running your application locally on your system, on port `8080` then we have the endpoint as `http://localhost:8080/callback`. We are going to call this URI as Redirect URI.

## 2. Update Redirect URI on developer portal
Log onto the Upstox's developer portal and edit your _app_. You'll see the field to enter the _Redirect URI_. Enter `http://localhost:8080/callback` against that field and save/update.

> IMPORTANT: Every time, you change the Redirect URI, you'll have to update it on the developer portal too! 

## 1. Authorizing your app
1. Open a browser 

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