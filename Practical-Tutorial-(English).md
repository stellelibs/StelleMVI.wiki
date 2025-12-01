# StelleMVI: A Practical Tutorial

This guide will walk you through building a feature using StelleMVI, from setting up the basic components to implementing advanced patterns like parent-child ViewModels.

## 1. Core Concepts

- **`State`**: A `data class` that represents the complete state of your UI at any given moment. It is the single source of truth.
- **`Intent`**: An `object` or `data class` representing a user's action (e.g., button click, text input).
- **`Event`**: An internal action, usually triggered by business logic (like a Use Case finishing), that results in a state change.
- **`Reducer`**: A pure function that takes the current `State` and an `Event` to produce a new `State`.
- **`ViewModel`**: The orchestrator. It handles `Intents`, executes business logic (Use Cases), and sends `Events` to the `Reducer`.
- **`Screen`**: A Composable class that observes `State` changes, displays the UI, and sends `Intents` to the `ViewModel`.

## 2. Step-by-Step: Building a "Pokemon List" Feature

#### Step 1: Define Your State, Intents, and Effects

First, define the data structures that describe your screen.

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

// One-time side effects
data class NavigateToDetailEffect(val pokemon: Pokemon) : StelleEffect
```

#### Step 2: Create a Reducer

The reducer is a pure function that defines how the state changes in response to events.

```kotlin
class LandingReducer : StelleReducer<LandingState, StelleEvent> {
    override fun reduce(previousState: LandingState, event: StelleEvent): LandingState {
        return when (event) {
            is PokemonsLoadedEvent -> previousState.copy(
                isLoading = false,
                pokemons = event.pokemons
            )
            // For other events, return the state unmodified
            else -> previousState
        }
    }
}
```

#### Step 3: Create the ViewModel

The ViewModel connects everything. It handles intents, calls use cases, and sends events to the reducer.

```kotlin
class LandingViewModel(
    data: StelleData<LandingState>,
    reducer: LandingReducer,
    private val getPokemonsUseCase: GetPokemonsUseCase // Injected by Koin
) : StelleViewModelKoin<LandingState, StelleEvent>(data, reducer) {

    init {
        // Trigger the initial data load
        handleIntent(RefreshIntent)
    }

    override fun handleIntent(intent: StelleIntent) {
        when (intent) {
            is RefreshIntent -> fetchPokemonList()
            // Important for child ViewModel delegation
            else -> super.handleIntent(intent)
        }
    }

    private fun fetchPokemonList() {
        executeUseCase(
            useCase = getPokemonsUseCase,
            params = Unit,
            onSuccess = { pokemons -> sendEvent(PokemonsLoadedEvent(pokemons)) },
            onError = { /* Handle error state */ }
        )
    }
}
```

#### Step 4: Build the UI with `StelleScreenKoin`

The `Screen` class is a Composable that observes the state and renders the UI.

```kotlin
class LandingScreen(
    private val navigateToDetail: (Pokemon) -> Unit
) : StelleScreenKoin<LandingState, LandingViewModel>() {

    // Recommended but optional: Override viewModelClass for type-safe, direct injection 
    override val viewModelClass = LandingViewModel::class

    @Composable
    override fun Content(
        state: LandingState,
        onIntents: (StelleIntent) -> Unit
    ) {
        if (state.isLoading) {
            CircularProgressIndicator()
        } else {
            PokemonList(
                pokemons = state.pokemons,
                onPokemonClick = { /* ... */ }
            )
        }
    }

    override fun onEffect(effect: StelleEffect) {
        when (effect) {
            is NavigateToDetailEffect -> navigateToDetail(effect.pokemon)
        }
    }
}
```

#### Step 5: Configure Koin

Finally, wire up all the dependencies in your Koin module.

> **Note:** Because we overrode `viewModelClass` in `LandingScreen`, we don't need to use Koin scopes or `bind` the ViewModel to its base class for simple cases.

```kotlin
internal fun presentationModule() = module {
    // For LandingViewModel
    factory { LandingData(LandingState()) }
    factoryOf(::LandingReducer)
    viewModelOf(::LandingViewModel)

    // For any Use Cases
    factoryOf(::GetPokemonsUseCase)
}
```

## 3. Advanced: Parent-Child ViewModels

StelleMVI excels at breaking down complex screens. Let's say our `LandingScreen` has a complex filter section. We can extract its logic into a `LandingListViewModel`.

1.  **Create the Child ViewModel**: It must extend `StelleChildViewModelKoin`.
    
    ```kotlin
    class LandingListViewModel(...) : StelleChildViewModelKoin<LandingState, StelleEvent>(...) {
        // Child-specific logic...
    }
    ```

2.  **Create a Container**: The parent needs a container to hold its children.
    
    ```kotlin
    class LandingChildViewModelContainer(
        val listViewModel: LandingListViewModel
    ) : StelleChildViewModelContainer<LandingState> {
        override val childrenViewModels = listOf(listViewModel)
    }
    ```

3.  **Update Parent ViewModel**: The parent, `LandingViewModel`, must extend `StelleViewModelKoin`. Its `handleIntent` method will automatically delegate intents to its children.

4.  **Update Koin Module**: You must create a Koin `scope` for the parent ViewModel to define how its children are created.
    
    ```kotlin
    internal fun presentationModule() = module {
        // ... (LandingViewModel dependencies as before) ...
        viewModelOf(::LandingViewModel)

        // Scope for the parent ViewModel to provide its children
        scope<LandingViewModel> {
            factoryOf(::LandingListReducer)
            factoryOf(::LandingListViewModel)
            factory<StelleChildViewModelContainer<LandingState>> {
                LandingChildViewModelContainer(get()) // Koin injects LandingListViewModel
            }
        }
    }
    ```
This pattern allows you to build highly complex, yet perfectly decoupled, UI components.
