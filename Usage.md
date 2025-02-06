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
    implementation("com.github.perun-network:atala-prism-threshold:1.0-SNAPSHOT")
}
```

### Example: Using Threshold ECDSA Signing in Another Project

```kotlin
import perun_network.ecdsa_threshold.ECDSA
import perun_network.ecdsa_threshold.KeyShare

fun main() {
    // Load key shares from distributed key generation
    val keyShare = KeyShare.load("path/to/keyshare.json")

    // Sign a message
    val message = "Hello, threshold ECDSA!".toByteArray()
    val signature = ECDSA.sign(message, keyShare)

    println("Signature: ${signature.toHexString()}")
}
```
