# Koin Integration Guide

This guide explains how to integrate StelleMVI with **Koin** for robust and scalable dependency
injection. It assumes you have a basic understanding of StelleMVI's core concepts.

## 1. Required Modules

Make sure you are using the Koin integration modules for StelleMVI in your `build.gradle.kts` file:

```kotlin
// This recommended module includes everything for Compose and Koin
implementation("io.github.stellelibs:mvi-compose-koin:$stelleMVIVersion")
```

## 2. Using `StelleViewModelKoin` and `StelleScreenKoin`

The integration modules provide two key classes:

- **`StelleViewModelKoin`**: A `StelleViewModel` that can automatically inject its children
  ViewModels.
- **`StelleScreenKoin`**: A `StelleScreen` that automatically resolves your `ViewModel` from Koin.

## 3. Step-by-Step Integration

Let's refactor the "Pokemon List" feature from the basic tutorial to use Koin.

#### Step 1: Update the ViewModel

Modify `LandingViewModel` to extend `StelleViewModelKoin`. Its dependencies (`GetPokemonsUseCase`)
will now be provided by Koin via the constructor.

```kotlin
class LandingViewModel(
    data: StelleData<LandingState>,
    reducer: LandingReducer,
    private val getPokemonsUseCase: GetPokemonsUseCase // Injected by Koin
) : StelleViewModelKoin<LandingState, StelleEvent>(data, reducer) {
    
    // ... same logic as before ...
    
    private fun fetchPokemonList() {
        // We can now use the handy executeUseCase extension
        executeUseCase(
            useCase = getPokemonsUseCase,
            params = Unit,
            onSuccess = { pokemons -> sendEvent(PokemonsLoadedEvent(pokemons)) },
            onError = { /* Handle error state */ }
        )
    }
}
```

#### Step 2: Update the Screen

Modify `LandingScreen` to extend `StelleScreenKoin`. This removes the need to manually create the
`ViewModel`.

```kotlin
class LandingScreen(
    private val navigateToDetail: (Pokemon) -> Unit
) : StelleScreenKoin<LandingState, LandingViewModel>() {

    /* By overriding viewModelClass, Koin can inject the ViewModel directly
     This is the recommended approach for type-safety.
     this is opcional if not you need to inject it with the scope of the screen and bind to StelleViewModel
  scope<DetailScreen> {
        factory { DetailData() }
        factoryOf(::DetailReducer)
        viewModelOf(::DetailViewModel) bind StelleViewModel::class
    }
   */


    override val viewModelClass = LandingViewModel::class

    // The createViewModel() method is now gone!
    
    @Composable
    override fun Content(state: LandingState, onIntents: (StelleIntent) -> Unit) {
        // ... UI implementation remains the same ...
    }
    
    // ... onEffect implementation remains the same ...
}
```

#### Step 3: Configure Your Koin Module

Define how Koin should create your classes.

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

Because we overrode `viewModelClass` in `LandingScreen`, the setup is very clean. You don't need to
use Koin `scope` or `bind` the ViewModel to its base class.

## 4. Advanced: Parent-Child Injection

To inject child ViewModels, you must use a Koin `scope` for the parent.

```kotlin
internal fun presentationModule() = module {
    // ...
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

- **[Advanced Guide: Parent-Child ViewModels](https://github.com/stellelibs/StelleMVI/wiki/Advanced-Guide:-Parent-Child-ViewModels)**  
  *Explore the powerful Parent-Child pattern for managing complexity in large screens.*
