# Usage

This page will cover general usage of BandKit, including the general process of implementation.

## Implementation

BandKit is intended to be a monolithic, self-contained instance to communicate with Bandcamp.

The main class, aptly-named [BandKit](https://github.com/har-nick/BandKit/blob/master/library/src/commonMain/kotlin/uk/co/harnick/bandkit/core/BandKit), requires no parameters to access public functions. Simply instantiate it wherever is recommended according to your project structure guidelines:

```kotlin
val bandKit = BandKit()
```

BandKit requires a Bandcamp account token to access corresponding private data, including [download links to albums](https://github.com/har-nick/BandKit/blob/master/library/src/commonMain/kotlin/uk/co/harnick/bandkit/library/fetchItemDownloadLinks.kt) and [private library data](https://github.com/har-nick/BandKit/blob/master/library/src/commonMain/kotlin/uk/co/harnick/bandkit/library/fetchLibraryItems.kt#L49).

Your token should be passed as the raw, encoded string provided to you by Bandcamp's `identity` cookie.

## Configuration

BandKit bundles a [configuration class](https://github.com/har-nick/BandKit/blob/master/library/src/commonMain/kotlin/uk/co/harnick/bandkit/core/BandKit.kt#L59). For now, this only allows changing the user-agent used in requests.

If anyone can think of further configuration that would prove useful, please let me know, and I'll consider adding it.

## Passing a Custom Client

BandKit allows passing a custom [Ktor client](https://api.ktor.io/ktor-client/ktor-client-core/io.ktor.client/-http-client/index.html).

The only requirement for passing a client is to ensure the [ContentNegotiation Plugin](https://start.ktor.io/p/content-negotiation), along with the [JSON serializer](https://ktor.io/docs/client-serialization.html#register_json) is also installed.