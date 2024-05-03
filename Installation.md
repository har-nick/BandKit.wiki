## Gradle

To import this repository to your project, you can either import it directly, or through JitPack.

### Adding Repository

#### Manually

Make sure to generate a token with `read:packages` permission.

```gradle
maven("https://maven.pkg.github.com/har-nick/bandkit") {
    credentials {
        username = System.getenv("GH_USERNAME")
        password = System.getenv("GH_TOKEN_PACKAGE_READING")
    }
}
```

#### JitPack

See JitPack's [Documentation](https://docs.jitpack.io/).

### Implementation

To implement the library, you can either add it to your `build.gradle.kts` file directly, or use the fancy new `libs.versions.toml` file, and alias it.

#### build.gradle.kts

```kotlin
implementation("uk.co.harnick:bandkit:1.0-SNAPSHOT")
```

#### libs.versions.toml

```toml
bandkit = { module = "uk.co.harnick:bandkit", version = "1.0-SNAPSHOT" }
```

```kotlin
implementation(libs.bandkit)
```

## npm

```npm
npm install har-nick/BandKit --save
```