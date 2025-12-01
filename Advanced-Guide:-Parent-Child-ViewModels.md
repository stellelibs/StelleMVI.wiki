# Advanced Guide: Parent-Child ViewModels

The Parent-Child ViewModel pattern is an advanced feature in StelleMVI designed to solve a specific problem: **managing complexity in large, multi-functional screens**.

While you can build most features with a single ViewModel, this pattern becomes invaluable when a screen has multiple independent sections that still need to share a common state.

> **Note:** This is an optional, advanced pattern. For most screens, a single ViewModel is sufficient and recommended.

## 1. The Problem: The "Massive" ViewModel

Imagine a user dashboard screen. It might have:
- A profile header with the user's name and avatar.
- A list of recent notifications.
- A chart displaying recent activity.
- A list of quick actions.

Puting all the logic for these sections into a single `DashboardViewModel` can make it bloated, hard to test, and difficult to maintain.

## 2. The Solution: Decomposing the Screen

The Parent-Child pattern allows you to break down the screen's logic into smaller, focused ViewModels:

- **`DashboardViewModel` (Parent)**: Manages the overall `DashboardState`, handles global actions (like refreshing the entire screen), and acts as the orchestrator.
- **`ProfileHeaderViewModel` (Child)**: Manages only the logic for updating the user's profile information.
- **`NotificationsViewModel` (Child)**: Manages only the logic for fetching and dismissing notifications.

All these ViewModels **share the same `DashboardState`**, but each is responsible for a different part of it.

## 3. How It Works: The Core Components

- **`StelleViewModelKoin` (Parent)**: A ViewModel that can contain children. It automatically creates a Koin `scope` to manage its children's lifecycle.
- **`StelleChildViewModelKoin` (Child)**: A special ViewModel that has no state of its own. It reads from and writes to its parent's state.
- **`StelleChildViewModelContainer`**: A simple class that you implement to declare the list of child ViewModels for a given parent.

## 4. Step-by-Step Example

Let's implement a simplified Dashboard with a Profile Header.

#### Step 1: Define the Shared State and Events

```kotlin
// A single state is shared by the parent and all its children
data class DashboardState(
    val userName: String = "Loading...",
    val notifications: List<Notification> = emptyList(),
    val isHeaderLoading: Boolean = false
) : StelleState

// Event specific to the profile header
data class ProfileNameLoadedEvent(val newName: String) : StelleEvent

// Intent specific to the profile header
object FetchNewProfileNameIntent : StelleIntent
```

#### Step 2: Create the Child ViewModel

The child handles a small, specific piece of logic. Note that it extends `StelleChildViewModelKoin` and shares the parent's `State`.

```kotlin
class ProfileHeaderViewModel(
    private val profileRepository: ProfileRepository
) : StelleChildViewModelKoin<DashboardState, StelleEvent>(ProfileHeaderReducer()) {

    override fun handleIntent(intent: StelleIntent) {
        if (intent is FetchNewProfileNameIntent) {
            // This child only cares about this one intent
            viewModelScope.launch {
                val newName = profileRepository.fetchUserName()
                sendEvent(ProfileNameLoadedEvent(newName))
            }
        }
    }
}

// The child has its own reducer to modify the shared state
class ProfileHeaderReducer : StelleReducer<DashboardState, StelleEvent> {
    override fun reduce(previousState: DashboardState, event: StelleEvent): DashboardState {
        return if (event is ProfileNameLoadedEvent) {
            previousState.copy(userName = event.newName)
        } else {
            previousState
        }
    }
}
```

#### Step 3: Create the Parent ViewModel and Container

The parent orchestrates the children. It must implement `StelleChildViewModelContainer` via a helper class to declare its children.

```kotlin
// The container lists the children
class DashboardChildContainer(
    val profileHeaderViewModel: ProfileHeaderViewModel
) : StelleChildViewModelContainer<DashboardState> {
    override val childrenViewModels = listOf(profileHeaderViewModel)
}

// The Parent ViewModel
class DashboardViewModel(
    data: StelleData<DashboardState>,
    reducer: DashboardReducer,
) : StelleViewModelKoin<DashboardState, StelleEvent>(data, reducer) {

    // The parent's handleIntent will automatically delegate to its children.
    // It can also handle its own global intents, like a full-screen refresh.
    override fun handleIntent(intent: StelleIntent) {
        // e.g., handle a global RefreshDashboardIntent
        super.handleIntent(intent) // This is crucial to pass the intent to the children
    }
}
```

#### Step 4: Configure Koin with a Scope

To make this work, you **must** use a Koin `scope` for the parent ViewModel. This tells Koin how to build the children whenever an instance of the parent is created.

```kotlin
val dashboardModule = module {
    // Dependencies for the Parent
    factory { DashboardData(DashboardState()) }
    factoryOf(::DashboardReducer)
    viewModelOf(::DashboardViewModel)

    // Scope for the Parent to define its Children
    scope<DashboardViewModel> {
        // 1. Define dependencies for the child
        factoryOf(::ProfileHeaderReducer)
        factoryOf(::ProfileHeaderViewModel)

        // 2. Define the container that links them
        factory<StelleChildViewModelContainer<DashboardState>> {
            DashboardChildContainer(get()) // Koin injects the ProfileHeaderViewModel
        }
    }
}
```

Now, your complex `DashboardScreen` can be built from smaller, focused Composables, each interacting with its own dedicated ViewModel logic, while the state remains consistent and unified.
