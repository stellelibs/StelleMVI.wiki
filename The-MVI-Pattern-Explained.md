# The MVI Pattern (Model-View-Intent) Explained

Model-View-Intent (MVI) is a cyclical and unidirectional architectural pattern that ensures your application's state is predictable, consistent, and easy to debug. The core principle is the **Single Source of Truth**: all UI state for a screen comes from one place, and it only changes in response to well-defined events.

StelleMVI is a lightweight implementation of this pattern. Let's break down its core components.

## The Core Components of StelleMVI

### 1. State
The **Model** in MVI. It is a simple, immutable data class that represents the entire state of a screen at a single point in time. Any change, from a loading spinner to a list of items, must be reflected in this object.
- **In StelleMVI**: Any class that implements the `StelleState` interface.

### 2. Intent
Represents a user's *intention* to perform an action, such as clicking a button, typing in a search bar, or pulling to refresh.
- **In StelleMVI**: Any `object` or `class` that implements the `StelleIntent` interface.

### 3. ViewModel/Data (or Store)
The central orchestrator. Its job is to:
- **Receive Intents** from the View.
- **Execute business logic** (often by calling a `UseCase`).
- **Emit Events** that will be processed by a `Reducer` to create a new state.
- **Expose the `State`** as an observable stream for the View.
- **Trigger one-time `Effects`**.
- **In StelleMVI**: A class that extends `StelleViewModel` or `StelleViewModelKoin` and `StelleData.

### 4. Event
An internal action that represents a completed operation. While an `Intent` is *what the user wants to do*, an `Event` is *what has happened* as a result of some logic. For example, a `LoadDataIntent` might result in a `DataLoadedEvent` or a `DataLoadingErrorEvent`.
- **In StelleMVI**: Any `object` or `class` that implements the `StelleEvent` interface.

### 5. Reducer
A **pure function** with a simple responsibility: take the previous `State` and an `Event` and produce a new `State`. Reducers must be free of side effects (like network calls) and only perform state transformations.
- **In StelleMVI**: A class that implements the `StelleReducer` interface.

### 6. View (or Screen)
The UI layer. It has only two main responsibilities:
1.  **Render the State**: Observe the `State` stream from the `ViewModel` and display it.
2.  **Capture User Input**: Translate user interactions into `Intents` and send them to the `ViewModel`.
- **In StelleMVI**: A class that extends `StelleScreen` or `StelleScreenKoin` .

### 7. Effect (Side-Effect)
Represents a one-time action that the View should perform, such as navigating to another screen, showing a Toast, or displaying a SnackBar. Unlike `State`, which is persistent, an `Effect` is consumed once and then forgotten.
- **In StelleMVI**: Any `object` or `class` that implements the `StelleEffect` interface.

## The Unidirectional Data Flow

The magic of MVI lies in its predictable, cyclical data flow.

```mermaid
graph TD
    subgraph "UI Layer"
        View["<b>View / Screen</b><br/>(StelleScreen)"]
    end

    subgraph "Presentation Logic (ViewModel)"
        ViewModel["<b>ViewModel</b><br/>(StelleViewModel / StelleViewModelKoin)"]
        Reducer["<b>Reducer</b><br/>(StelleReducer)"]
        State["<b>State</b><br/>(StelleState)"]
        Effect["<b>Effect</b><br/>(StelleEffect)"]
    end

    subgraph "Business Logic (Optional)"
        UseCase["<b>UseCase</b><br/>(StelleUseCase)"]
    end

    View -- "1. Envía Intent<br/>(StelleIntent)" --> ViewModel
    ViewModel -- "2. Llama a" --> UseCase
    UseCase -- "3. Devuelve un Resultado" --> ViewModel
    ViewModel -- "4. Crea un Event<br/>(StelleEvent)" --> Reducer
    Reducer -- "5. Crea un nuevo" --> State
    ViewModel -- "6. Guarda y expone el" --> State
    State -- "7. Es observado por la" --> View
    ViewModel -. "8. Dispara un" .-> Effect
    Effect -. "9. Es manejado por la" .-> View

    style ViewModel fill:#D6E3FF,stroke:#415F91,stroke-width:2px
    style View fill:#F3F3FA,stroke:#44474E,stroke-width:1px
    style State fill:#E7E8EE,stroke:#44474E,stroke-width:1px
    style Effect fill:#FFF,stroke:#006A66,stroke-width:2px,stroke-dasharray: 5 5
```


1.  The **User** interacts with the **View** (e.g., clicks a button).
2.  The **View** translates this interaction into an **Intent** (e.g., `IncrementIntent`) and sends it to the **ViewModel**.
3.  The **ViewModel** receives the **Intent** and executes the appropriate business logic.
4.  After the logic is complete, the **ViewModel** creates an **Event** (e.g., `CounterIncrementedEvent`).
5.  The **ViewModel** sends this **Event** to the **Reducer**.
6.  The **Reducer** takes the current **State** and the **Event**, and produces a new, updated **State**.
7.  The **ViewModel** saves this new **State** and exposes it through its observable `State` stream.
8.  The **View**, which is observing the `State` stream, automatically receives the new **State** and re-renders itself to reflect the changes.

The loop is complete. This ensures that the UI is always a direct function of the state, making your app easier to reason about and test.
