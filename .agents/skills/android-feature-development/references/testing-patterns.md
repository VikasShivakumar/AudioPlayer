# Testing Patterns in AndroidAudioPlayer

## Test Stack (from `gradle/libs.versions.toml`)
- **Unit tests (`app/src/test/`):** JUnit 4 (`org.junit.Test`), MockK (`io.mockk.*`), `kotlinx-coroutines-test` (`runTest`, `UnconfinedTestDispatcher`).
- **Instrumented / Compose UI tests (`app/src/androidTest/`):** `androidx.compose.ui:ui-test-junit4`, Espresso, `androidx.test.ext:junit`.

## ViewModel Unit Test Template

ViewModels in this codebase expose flows using `SharingStarted.WhileSubscribed(5000)`. Always use `MainDispatcherRule` and collect the `StateFlow` in `backgroundScope` with `UnconfinedTestDispatcher(testScheduler)` so upstream flows activate deterministically:

```kotlin
class ExampleViewModelTest {

    @get:Rule
    val mainDispatcherRule = MainDispatcherRule()

    private val mediaRepository: MediaRepository = mockk()

    @Test
    fun `emits expected state when repository returns items`() = runTest {
        every { mediaRepository.getAllTracks() } returns flowOf(listOf(sampleTrack))

        val viewModel = ExampleViewModel(mediaRepository)

        backgroundScope.launch(UnconfinedTestDispatcher(testScheduler)) {
            viewModel.tracks.collect {}
        }

        assertEquals(1, viewModel.tracks.value.size)
    }
}
```

## Guidelines
- Use backtick descriptive test names matching existing tests (e.g., `` `initialization loads album and tracks` ``).
- Prefer testing mappers, use cases, repository logic, and ViewModels in `app/src/test/` so they run fast in CI without an emulator.
- Keep `MainDispatcherRule` from `com.vikas.androidaudioplayer.util.MainDispatcherRule` for every ViewModel or coroutine test touching `Dispatchers.Main`.
- Run a single test class quickly with:
  ```bash
  ./gradlew testDebugUnitTest --tests "com.vikas.androidaudioplayer.<package>.<TestClass>"
  ```
