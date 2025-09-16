This page covers the process of getting your Bandcamp account's token, to be used with BandKit's functions accessing private data.

## An Explanation

Bandcamp uses a long-lasting (expires in 10 years or so?) cookie called `identity` as a token.

To my knowledge, no other cookies are required for functionality.

## Retrieval

### Android

You can leverage [`CookieManager`](https://developer.android.com/reference/android/webkit/CookieManager) in an Android WebView to get your token, like so:

```kotlin
val token = CookieManager().getCookie("https://bandcamp.com")["identity"]
```

### Desktop (Kotlin)

You can fetch cookies via [KevinnZou/compose-webview-multiplatform](https://github.com/KevinnZou/compose-webview-multiplatform) in much the same fashion as on Android:

```kotlin
val state = rememberWebViewState("https://bandcamp.com")
val token = state.cookieManager.getCookies("https://bandcamp.com")["identity"]
```

### Desktop (Web)

You can find it by logging in to Bandcamp, and then accessing it via your Developer Console like so:

![alt](https://i.imgur.com/YR3CqFW.png)