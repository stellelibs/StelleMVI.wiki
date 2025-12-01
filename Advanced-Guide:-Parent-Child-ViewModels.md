# Advanced Guide: Parent-Child ViewModels

The Parent-Child ViewModel pattern is an advanced feature in StelleMVI designed to solve a specific
problem: **managing complexity in large, multi-functional screens**.

While you can build most features with a single ViewModel, this pattern becomes invaluable when a
screen has multiple independent sections that still need to share a common state.

> **Note:** This is an optional, advanced pattern. For most screens, a single ViewModel is
> sufficient and recommended.

## 1. The Problem: The "Massive" ViewModel

Imagine a `PokemonDetailScreen`. It needs to display:

- Basic info (name, image).
- A detailed list of base stats (HP, Attack, Defense, etc.).
- A potentially long and filterable list of learnable moves.

Puting all the logic for fetching stats, fetching moves, and handling filtering into a single
`PokemonDetailViewModel` can make it bloated and hard to maintain.

## 2. The Solution: Decomposing the Screen

The Parent-Child pattern allows you to break down the screen's logic into smaller, focused
ViewModels:

- **`PokemonDetailViewModel` (Parent)**: Manages the overall `PokemonDetailState` and the currently
  selected Pokémon.
- **`StatsViewModel` (Child)**: Manages only the logic for fetching and displaying the Pokémon's
  stats.
- **`MovesViewModel` (Child)**: Manages only the logic for fetching, displaying, and filtering the
  Pokémon's moves.

All these ViewModels **share the same `PokemonDetailState`**, but each is responsible for a
different part of it.

## 3. How It Works: The Core Components

- **`StelleViewModelKoin` (Parent)**: A ViewModel that creates a Koin `scope` to manage its
  children's lifecycle.
- **`StelleChildViewModelKoin` (Child)**: A ViewModel that reads from and writes to its parent's
  state.
- **`StelleChildViewModelContainer`**: A class that declares the list of child ViewModels for a
  given parent.

## 4. Step-by-Step Example

Let's implement our `PokemonDetailScreen` with `StatsViewModel` and `MovesViewModel` as children.

#### Step 1: Define the Shared State and Events

```kotlin
// A single state is shared by the parent and all its children
data class PokemonDetailState(
    val pokemon: Pokemon? = null,
    val statsState: StatsState = StatsState(),
    val movesState: MovesState = MovesState()
) : StelleState

// Events specific to the children
data class StatsLoadedEvent(val stats: List<Stat>) : StelleEvent
data class MovesLoadedEvent(val moves: List<Move>) : StelleEvent

// Intents specific to the children
object LoadStatsIntent : StelleIntent
object LoadMovesIntent : StelleIntent
```

#### Step 2: Create the Child ViewModels (with UseCases)

Each child handles a small, specific piece of logic using its own `UseCase`.

```kotlin
// StatsViewModel (Child)
class StatsViewModel(
    private val getStatsUseCase: GetPokemonStatsUseCase
) : StelleChildViewModelKoin<PokemonDetailState, StelleEvent>(StatsReducer()) {

    init {
        // The child can trigger its own logic
        handleIntent(LoadStatsIntent)
    }

    override fun handleIntent(intent: StelleIntent) {
        if (intent is LoadStatsIntent) {
            // This child only cares about this one intent
            executeUseCase(
                useCase = getStatsUseCase,
                params = data.state.value.pokemon.id, // Reads from shared state
                onSuccess = { stats -> sendEvent(StatsLoadedEvent(stats)) },
                onError = { /* ... */ }
            )
        }
    }
}

// MovesViewModel (Child) - Similar structure...
class MovesViewModel(
    private val getMovesUseCase: GetPokemonMovesUseCase
) : StelleChildViewModelKoin<PokemonDetailState, StelleEvent>(MovesReducer()) {
    // ... handles LoadMovesIntent and sends MovesLoadedEvent ...
}

// Each child can have its own Reducer to modify the shared state


        /**
         * A sealed interface for events that are specific to the Stats section.
         * This ensures type safety for the child reducer.
         */
sealed interface StatsEvent : StelleEvent {
    data object StatsLoadingEvent : StatsEvent
    data class StatsLoadedEvent(val stats: List<Stat>) : StatsEvent
}

/**
 * A reducer that composes state updates for the `statsSection` of the [PokemonDetailState].
 *
 * It acts as a "master" reducer that delegates the actual logic to a more specific,
 * pure function (`reduceStatsState`), following the principle of reducer composition.
 * By defining its event type as `StatsEvent`, it ensures it will only operate on relevant events.
 */
class StatsReducer : StelleReducer<PokemonDetailState, StatsEvent> {

    /**
     * The main reduce function. Because the event type is guaranteed to be `StatsEvent`,
     * it directly delegates the state update to the child reducer.
     */
    override fun reduce(previousState: PokemonDetailState, event: StatsEvent): PokemonDetailState =
        previousState.copy(
            statsSection = reduceStatsState(previousState.statsSection, event)
        )

    /**
     * A pure "child" reducer that only knows how to handle `StatsState` and `StatsEvent`.
     * It contains the actual state transformation logic for its domain.
     */
    private fun reduceStatsState(previousState: StatsState, event: StatsEvent): StatsState {
        return when (event) {
            is StatsEvent.StatsLoadingEvent -> {
                previousState.copy(isLoading = true)
            }
            is StatsEvent.StatsLoadedEvent -> {
                previousState.copy(
                    isLoading = false,
                    stats = event.stats
                )
            }
        }
    }
}
class MovesReducer : StelleReducer<PokemonDetailState, StelleEvent> { /* ... */ }
```

#### Step 3: Create the Parent ViewModel and Container

The parent orchestrates the children. The container now correctly lists all children.

```kotlin
// The container lists ALL children
class DetailChildContainer(
    val statsViewModel: StatsViewModel,
    val movesViewModel: MovesViewModel
) : StelleChildViewModelContainer<PokemonDetailState> {
    override val childrenViewModels = listOf(statsViewModel, movesViewModel)
}

// The Parent ViewModel
class PokemonDetailViewModel(
    data: StelleData<PokemonDetailState>,
    reducer: PokemonDetailReducer, // Parent can have its own reducer for global state
) : StelleViewModelKoin<PokemonDetailState, StelleEvent>(data, reducer) {

    // The parent's handleIntent automatically delegates to its children.
    // It can also handle its own global intents if needed.
    override fun handleIntent(intent: StelleIntent) {
        super.handleIntent(intent) // This is crucial to pass the intent to ALL children
    }
}
```

#### Step 4: Configure Koin with a Scope

You **must** use a Koin `scope` for the parent to define how its children are built.

```kotlin
val detailModule = module {
    // Dependencies for the Parent
    factory { PokemonDetailData(...) }
    factoryOf(::PokemonDetailReducer)
    viewModelOf(::PokemonDetailViewModel)

    // Dependencies for the Children (UseCases)
    factoryOf(::GetPokemonStatsUseCase)
    factoryOf(::GetPokemonMovesUseCase)

    // Scope for the Parent to define its Children and their dependencies
    scope<PokemonDetailViewModel> {
        // 1. Define dependencies for the children
        factoryOf(::StatsReducer)
        factoryOf(::MovesReducer)
        factoryOf(::StatsViewModel)
        factoryOf(::MovesViewModel)

        // 2. Define the container that links them all
        factory<StelleChildViewModelContainer<PokemonDetailState>> {
            DetailChildContainer(get(), get()) // Koin injects both children
        }
    }
}
```

Now, your `PokemonDetailScreen` can be built from smaller, focused Composables (
`PokemonStatsSection`, `PokemonMovesSection`), keeping your UI and logic perfectly decoupled and
maintainable.

- **Learn how to integrate StelleMVI with Koin:** *
  *[Koin Integration Guide](https://github.com/stellelibs/StelleMVI/wiki/Koin-Integration-Guide)**

