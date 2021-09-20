1. Change dependencies:
```gradle
dependencies {
    // REMOVE
    // "org.koin:koin-androidx-compose:X.Y.Z"
    
    // ADD
    implementation "dev.burnoo:cokoin-jetpack:0.1.8"
}
```
2. Move Koin initialization from `Application` class to `@Composable Koin`:
    
    a) Remove `startKoin` block from `Application`
    
    b) Wrap your app `@Composable` with `@Composable Koin`:
```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            Koin(appDeclaration = { modules(appModule) }) {
                App()
            }
        }
    }
}
