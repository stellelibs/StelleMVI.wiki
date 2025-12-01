# UseCase Module Guide

The `usecase` module in StelleMVI provides a clean way to structure your business logic, separating it from the presentation layer (ViewModels) and the data layer (Repositories).

## 1. Core Concept: `StelleUseCase`

A Use Case (also known as an Interactor) represents a single, specific business operation.

The module provides the `StelleUseCase<in Params, R>` interface:

```kotlin
interface StelleUseCase<in Params, R> {
    suspend operator fun invoke(params: Params): StelleResult<R>
}
```
- **`Params`**: The input parameters for the operation. Use `Unit` if no parameters are needed.
- **`R`**: The type of the successful result.
- It returns a `StelleResult`, which is either a `Success` containing your data or an `Error` containing an exception.

## 2. Creating a Use Case

Here’s how you would implement a use case to fetch a list of Pokémon.

```kotlin
class GetPokemonsUseCase(
    private val pokemonRepository: PokemonRepository // Injected dependency
) : StelleUseCase<Unit, List<Pokemon>> {

    override suspend operator fun invoke(params: Unit): StelleResult<List<Pokemon>> {
        return try {
            val pokemons = pokemonRepository.getPokemons()
            StelleResult.Success(pokemons)
        } catch (e: Exception) {
            StelleResult.Error(e)
        }
    }
}
```

## 3. Executing a Use Case from a ViewModel

The `usecase` module provides a helpful extension function, `executeUseCase`, on `ViewModel`. This function automatically handles coroutine scopes and dispatchers.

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
1. It launches a coroutine in the `viewModelScope`.
2. It executes the use case on a background dispatcher (`IO` by default).
3. It delivers the `onSuccess` or `onError` result back on the main UI dispatcher.
