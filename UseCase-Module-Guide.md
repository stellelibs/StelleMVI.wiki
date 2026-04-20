# UseCase Module Guide

The `usecase` module in StelleMVI provides a clean way to structure your business logic, separating
it from the presentation layer (ViewModels) and the data layer (Repositories).

## 1. Core Concept: `StelleUseCase`

A Use Case represents a single, specific business operation.

The module provides the `StelleUseCase<in Params, R>` interface:

```kotlin
interface StelleUseCase<in Params, R> {
    suspend operator fun invoke(params: Params): Result<R>
}
```

- **`Params`**: The input parameters for the operation. Use `Unit` if no parameters are needed.
- **`R`**: The type of the successful result.
- It returns a standard **`kotlin.Result<R>`**, which is either a `success` containing your data
  or a `failure` containing the thrown `Throwable`.

> **Tip:** Because `invoke` is an `operator`, you can call a use case as if it were a function:
> `val result = myUseCase(params)`.

## 2. Creating a Use Case

You can implement `StelleUseCase` directly. Remember to catch exceptions yourself and wrap the
outcome into a `Result`:

```kotlin
class GetPokemonsUseCase(
    private val pokemonRepository: PokemonRepository
) : StelleUseCase<Unit, List<Pokemon>> {

    override suspend fun invoke(params: Unit): Result<List<Pokemon>> = try {
        Result.success(pokemonRepository.getPokemons())
    } catch (e: Exception) {
        Result.failure(e)
    }
}
```

Or, more idiomatically, with `runCatching`:

```kotlin
override suspend fun invoke(params: Unit): Result<List<Pokemon>> =
    runCatching { pokemonRepository.getPokemons() }
```

## 3. Skipping the Boilerplate: `StelleUseCaseSafe`

If all your use cases follow the same pattern — run some business logic, wrap any thrown
exception into a `Result.failure` — you can extend **`StelleUseCaseSafe`** instead. It handles
the `try/catch` for you, lets `CancellationException` propagate by default (so structured
concurrency keeps working), and exposes two hooks to customise the behaviour.

```kotlin
class GetPokemonsUseCase(
    private val pokemonRepository: PokemonRepository
) : StelleUseCaseSafe<Unit, List<Pokemon>>() {

    override suspend fun perform(params: Unit): List<Pokemon> =
        pokemonRepository.getPokemons()
}
```

Just write the happy path in `perform` — any exception thrown from it is automatically
captured into a `Result.failure`.

### Customising error handling

Override `handleException` to wrap exceptions into a domain error or recover to a default value:

```kotlin
class GetPokemonsUseCase(...) : StelleUseCaseSafe<Unit, List<Pokemon>>() {

    override suspend fun perform(params: Unit): List<Pokemon> =
        pokemonRepository.getPokemons()

    override fun handleException(e: Throwable): Result<List<Pokemon>> = when (e) {
        is IOException -> Result.failure(NetworkError(e))
        else -> Result.failure(e)
    }
}
```

### Cancellation

By default `StelleUseCaseSafe` re-throws `CancellationException` so the surrounding coroutine
scope can actually be cancelled. Override `propagateCancellation` and return `false` only if
you have a very specific reason to route cancellation through `handleException` like any other
exception — doing so breaks structured concurrency in most cases.

## 4. Executing a Use Case from a ViewModel

The `usecase` module provides a helpful extension function, `executeUseCase`, on `ViewModel`.
This function automatically handles coroutine scopes and dispatchers.

```kotlin
class LandingViewModel(...) : StelleViewModel(...) {

    private fun fetchPokemonList() {
        executeUseCase(
            useCase = getPokemonsUseCase,
            params = Unit,
            onSuccess = { pokemons ->
                // This block is executed on the main thread
                sendEvent(PokemonsLoadedEvent(pokemons))
            },
            onError = { throwable ->
                // This block is also on the main thread
                /* Handle error state */
            }
        )
    }
}
```

**What `executeUseCase` does:**
1. Launches a coroutine in the `viewModelScope`.
2. Executes the use case on a background dispatcher (`IO` by default).
3. Delivers the `onSuccess` or `onError` callback back on the main UI dispatcher.

## 5. Consuming the Result Directly

When you are outside a ViewModel (e.g. chaining use cases, writing tests) you can work with the
returned `Result` directly using the standard library helpers:

```kotlin
val result: Result<List<Pokemon>> = getPokemonsUseCase(Unit)

result.fold(
    onSuccess = { pokemons -> /* ... */ },
    onFailure = { throwable -> /* ... */ }
)

// Or:
result.getOrNull()
result.exceptionOrNull()
result.getOrThrow()
result.map { it.size }
result.recover { emptyList() }
```

## 6. Migrating from Older Versions

Earlier versions of StelleMVI shipped a custom `StelleResult` sealed class. It has been
removed in favour of `kotlin.Result`. If you are upgrading from an older version, see the
[Migration Guide](https://github.com/stellelibs/StelleMVI/blob/main/MIGRATION.md) for
step-by-step instructions.
