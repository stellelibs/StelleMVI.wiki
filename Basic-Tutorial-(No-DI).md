# Basic Tutorial (No Dependency Injection)

This guide will walk you through building a feature using the core `mvi` and `mvi-compose` modules of StelleMVI. It intentionally avoids dependency injection to focus on the fundamental MVI pattern.

## 1. Core Concepts

- **`State`**: A `data class` that represents the complete state of your UI.
- **`Intent`**: An `object` or `data class` representing a user's action.
- **`Event`**: An internal action that results in a state change.
- **`Reducer`**: A pure function that takes the current `State` and an `Event` to produce a new `State`.
- **`ViewModel`**: The orchestrator that handles `Intents`, executes logic, and sends `Events`.
- **`Screen`**: A Composable class that observes `State` and sends `Intents`.

## 2. Step-by-Step: Building a "Pokemon List" Feature

#### Step 1: Define Your State, Intents, and Events

```kotlin
// The UI State
data class LandingState(
    val isLoading: Boolean = true,
    val pokemons: List<Pokemon> = emptyList()
) : StelleState

// User actions
object RefreshIntent : StelleIntent

// Internal system events
data class PokemonsLoadedEvent(val pokemons: List<Pokemon>) : StelleEvent
```

#### Step 2: Create a Reducer

The reducer defines how the state changes in response to events.

```kotlin
class LandingReducer : StelleReducer<LandingState, StelleEvent> {
    override fun reduce(previousState: LandingState, event: StelleEvent): LandingState {
        return when (event) {
            is PokemonsLoadedEvent -> previousState.copy(
                isLoading = false,
                pokemons = event.pokemons
            )
            else -> previousState
        }
    }
}
```

#### Step 3: Create the ViewModel

The ViewModel connects everything. Since we are not using DI, we will instantiate our dependencies manually.

```kotlin
class LandingViewModel(
    // Dependencies are passed in the constructor
    private val getPokemonsUseCase: GetPokemonsUseCase
) : StelleViewModel<LandingState, StelleEvent>(
    // Provide the initial state and reducer directly or you can pass by contructor
    data = StelleData(initialState = LandingState()),
    reducer = LandingReducer()
) {

    init {
        handleIntent(RefreshIntent) // Trigger initial data load
    }

    override fun handleIntent(intent: StelleIntent) {
        when (intent) {
            is RefreshIntent -> fetchPokemonList()
        }
    }

    private fun fetchPokemonList() {
        // We can't use the `executeUseCase` extension here, so we do it manually
        viewModelScope.launch {
            val result = withContext(Dispatchers.Default) { getPokemonsUseCase(Unit) }
            result.fold(
                onSuccess = { pokemons -> sendEvent(PokemonsLoadedEvent(pokemons)) },
                onError = { /* Handle error state */ }
            )
        }
    }
}
```

#### Step 4: Build the UI with `StelleScreen`

The `Screen` class observes the state and renders the UI. Here, we use the base `StelleScreen` and manually create our `ViewModel`.

```kotlin
class LandingScreen(
    private val navigateToDetail: (Pokemon) -> Unit
) : StelleScreen<LandingState, LandingViewModel>() {


    @Composable
    override fun createViewModel(): LandingViewModel {
        // Manually create the ViewModel and its dependencies you can do it with your DI
        // You can use the optional modules for koin  **Learn how to integrate StelleMVI with Koin:** **[Koin Integration Guide](https://github.com/stellelibs/StelleMVI/wiki/Koin-Integration-Guide)**
        val getPokemonsUseCase = GetPokemonsUseCase(...)
        return  val viewModel: LoginViewModel = viewModel(
        factory = PokemonViewModelFactory(getPokemonsUseCase)
       )

    }

    @Composable
    override fun Content(state: LandingState, onIntents: (StelleIntent) -> Unit) {
        if (state.isLoading) {
            CircularProgressIndicator()
        } else {
            PokemonList(
                pokemons = state.pokemons,
                onPokemonClick = { /* ... */ }
            )
        }
    }
    // ... onEffect implementation ...
}
```

## Next Steps

This tutorial covers the basic, manual setup of StelleMVI. For cleaner architecture and easier dependency management in a real-world application, integrating a service locator or dependency injection framework is highly recommended.

- **Learn how to integrate StelleMVI with Koin:** **[Koin Integration Guide](https://github.com/stellelibs/StelleMVI/wiki/Koin-Integration-Guide)**

- **[Advanced Guide: Parent-Child ViewModels](https://github.com/stellelibs/StelleMVI/wiki/Advanced-Guide:-Parent-Child-ViewModels)**  
    *Explore the powerful Parent-Child pattern for managing complexity in large screens.*
