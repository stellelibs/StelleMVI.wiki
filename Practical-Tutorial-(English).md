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
