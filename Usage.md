## Running the Application
Run the application using:
```bash
./gradlew run
```
Modify the `message` variable to sign different messages.

## Using the Library in Other Projects

You can integrate this library into other Kotlin-based projects by adding the following to your `build.gradle.kts` using JitPack:

```kotlin
repositories {
    maven { url = uri("https://jitpack.io") }
}

dependencies {
    implementation("com.github.perun-network:atala-prism-threshold:v0.1.1")
}
```

### Example: Using Threshold ECDSA Signing in Another Project

```kotlin
import perun_network.ecdsa_threshold.sign.Signer

class BackendSigner (
    val name: String,
    val thresholdSigner : Signer,
)
```

