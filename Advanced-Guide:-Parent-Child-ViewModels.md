# Advanced Guide: Parent-Child ViewModels

The Parent-Child ViewModel pattern is an advanced feature in StelleMVI designed to solve a specific problem: **managing complexity in large, multi-functional screens**.

While you can build most features with a single ViewModel, this pattern becomes invaluable when a screen has multiple independent sections that still need to share a common state.

> **Note:** This is an optional, advanced pattern. For most screens, a single ViewModel is sufficient and recommended.

## 1. The Problem: The "Massive" ViewModel

Imagine a `PokemonDetailScreen`. It needs to display:
- Basic info (name, image).
- A detailed list of base stats (HP, Attack, Defense, etc.).
- A potentially long and filterable list of learnable moves.

Puting all the logic for fetching stats, fetching moves, and handling filtering into a single `PokemonDetailViewModel` can make it bloated and hard to maintain.

## 2. The Solution: Decomposing the Screen

The Parent-Child pattern allows you to break down the screen's logic into smaller, focused ViewModels:

- **`PokemonDetailViewModel` (Parent)**: Manages the overall `PokemonDetailState` and the currently selected Pokémon.
- **`StatsViewModel` (Child)**: Manages only the logic for fetching and displaying the Pokémon's stats.
- **`MovesViewModel` (Child)**: Manages only the logic for fetching, displaying, and filtering the Pokémon's moves.

All these ViewModels **share the same `PokemonDetailState`**, but each is responsible for a different part of it.

## 3. How It Works: The Core Components

- **`StelleParentViewModel`**: The base class for any ViewModel that can contain children.
- **`StelleChildViewModel`**: A special ViewModel that has no state of its own; it reads from and writes to its parent's state.
- **`StelleChildViewModelContainer`**: A simple class that you implement to declare the list of child ViewModels for a given parent.
- **Koin Integration (Optional)**: Classes like `StelleViewModelKoin` and `StelleChildViewModelKoin` automate the process of connecting parents and children.

## 4. Implementation with Koin (Recommended Approach)

Using the Koin integration modules is the recommended way to implement this pattern, as it automates the creation and connection of your ViewModels.

#### Step 1: Define the Shared State and Events

(This step is the same for both manual and Koin implementations).

```kotlin
// A single state is shared by the parent and all its children
data class PokemonDetailState(
    val pokemon: Pokemon, // Set by the parent
    val stats: List<Stat> = emptyList(),
    val moves: List<Move> = emptyList(),
    val isLoadingStats: Boolean = false,
    val isLoadingMoves: Boolean = false
) : StelleState

// ... Events and Intents for children ...
```

#### Step 2: Create the Child ViewModels (with UseCases)

Each child extends `StelleChildViewModelKoin`.

```kotlin
class StatsViewModel(
    private val getStatsUseCase: GetPokemonStatsUseCase
) : StelleChildViewModelKoin<PokemonDetailState, StelleEvent>(StatsReducer()) {
    // ... logic to handle intents and use cases ...
}

class MovesViewModel(
    private val getMovesUseCase: GetPokemonMovesUseCase
) : StelleChildViewModelKoin<PokemonDetailState, StelleEvent>(MovesReducer()) {
    // ... logic to handle intents and use cases ...
}
```

#### Step 3: Create the Parent ViewModel and Container

The Parent extends `StelleViewModelKoin`. The container lists all children.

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
    reducer: PokemonDetailReducer,
) : StelleViewModelKoin<PokemonDetailState, StelleEvent>(data, reducer) {
    // The parent's handleIntent automatically delegates to its children.
    override fun handleIntent(intent: StelleIntent) {
        super.handleIntent(intent) // This is crucial to pass the intent to ALL children
    }
}
```

#### Step 4: Configure Koin with a Scope

You **must** use a Koin `scope` for the parent to define how its children are built.

```kotlin
val detailModule = module {
    // ... Dependencies for Parent and Children ...
    viewModelOf(::PokemonDetailViewModel)

    // Scope for the Parent to define its Children and their dependencies
    scope<PokemonDetailViewModel> {
        // ... Child dependencies (Reducers, ViewModels) ...
        
        // Define the container that links them all
        factory<StelleChildViewModelContainer<PokemonDetailState>> {
            DetailChildContainer(get(), get()) // Koin injects both children
        }
    }
}
```

## 5. Manual Implementation (Without Koin)

The Parent-Child pattern can also be implemented without a dependency injection framework. This gives you full control but requires more manual setup.

#### Step 1: Use the Core MVI Classes

Your ViewModels should extend the base classes from the `mvi` module:
- Parent: `StelleViewModel`
- Child: `StelleChildViewModel`

#### Step 2: Manually Instantiate Children in the Parent

The Parent ViewModel is now responsible for creating its children and providing the container.

```kotlin
// The Parent ViewModel, now extending the base class
class PokemonDetailViewModel(
    data: StelleData<PokemonDetailState>,
    reducer: PokemonDetailReducer,
    // You must now pass all child dependencies to the parent
    getStatsUseCase: GetPokemonStatsUseCase,
    getMovesUseCase: GetPokemonMovesUseCase
) : StelleViewModel<PokemonDetailState, StelleEvent>(data, reducer) {

    // 1. Manually create instances of the children
    private val statsViewModel = StatsViewModel(getStatsUseCase)
    private val movesViewModel = MovesViewModel(getMovesUseCase)

    // 2. Override `children` to provide the container with the list of children
    override val children = object : StelleChildViewModelContainer<PokemonDetailState> {
        override val childrenViewModels = listOf(statsViewModel, movesViewModel)
    }

    // The `init` block in the base `StelleParentViewModel` automatically calls `setParents()`,
    // which establishes the connection. No extra work is needed here.

    override fun handleIntent(intent: StelleIntent) {
        // ... parent's logic ...
        super.handleIntent(intent) // Crucial: This now calls `doChildren { it.handleIntent(intent) }`
    }
}
```

In this setup:
- The Parent (`PokemonDetailViewModel`) acts as a factory for its children.
- It overrides the `children` property to provide an anonymous object that implements `StelleChildViewModelContainer`.
- The base `StelleParentViewModel` handles the rest, calling `setParent` on each child and delegating `handleIntent` calls.

This manual approach gives you full control but requires more boilerplate code, especially for managing the dependencies of child ViewModels. Using a DI framework like **Koin** automates this process, which is why it's the recommended approach for complex scenarios.
