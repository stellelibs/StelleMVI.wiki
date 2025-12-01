# Dispatchers Module Guide

The `dispatchers` module provides a simple and consistent way to manage `CoroutineDispatchers` across all targets in a Kotlin Multiplatform project.

## 1. The Problem in KMP

In KMP, `Dispatchers.IO` is only available on JVM/Android targets. On Native (iOS) and JS, there is no direct equivalent for I/O-bound operations, leading to platform-specific code (`#ifdefs`) for dispatching background tasks.

## 2. The Solution: `StelleDispatchers` and `IODispatcher`

This module solves the problem by providing:

- **`expect val IODispatcher`**: A declaration that requires each platform to provide an `actual` implementation of a dispatcher suitable for I/O operations.
- **`StelleDispatchers`**: A container class that groups the standard dispatchers (`io`, `ui`, `default`) for easy injection and use.

## 3. How It Works

- On **JVM/Android**, `actual val IODispatcher` is an alias for `Dispatchers.IO`.
- On **Native (iOS)**, `actual val IODispatcher` is an alias for `Dispatchers.Default`, which is backed by a default worker pool suitable for background tasks.
- On **JS**, `actual val IODispatcher` is also an alias for `Dispatchers.Default`.

This abstraction means you can always use `IODispatcher` for your background tasks, and the library ensures the right thing happens on every platform.

## 4. Usage

The `usecase` module's `executeUseCase` function uses `IODispatcher` by default for its background execution.

You can also inject `StelleDispatchers` or use `IODispatcher` directly in your classes when you need to switch contexts manually.

**Example: Manual Dispatching in a ViewModel**

```kotlin
class MyViewModel(
    private val dispatchers: StelleDispatchers // Injected by Koin
) : ViewModel() {

    fun doSomething() {
        viewModelScope.launch {
            val result = withContext(dispatchers.io) {
                // This runs on a background thread on all platforms
                myRepository.longRunningTask()
            }
            // Now back on the main thread
            _myState.value = result
        }
    }
}
```

By using the `dispatchers` module, you write your concurrency logic once and can be confident that it will behave correctly everywhere.
