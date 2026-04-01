## Overview

- Create a series of interconnected levels for a prototype game where students apply common design patterns to implement core gameplay systems.
- Use Unity’s built-in third-person controller or similar as a starting point but extend it with additional features that demonstrate their understanding of design patterns.
- Integrate Unity's new Input System to handle player inputs and interactions more flexibly and robustly.

## Key Design Patterns to Implement

### Factory Pattern
- **Purpose**: Use a factory to create various types of enemies or objects in the game. This allows for easy extension and customization of enemy types.
- **Example Implementation**: An `EnemyFactory` that generates different enemy types based on parameters or level requirements.

### Object Pool Pattern
- **Purpose**: Implement an object pool for managing reusable game objects such as projectiles, enemies, or effects to improve performance.
- **Example Implementation**: An `ObjectPool` class that holds a pool of reusable enemy instances.

### Singleton Pattern
- **Purpose**: Ensure only one instance of key game managers (e.g., `GameManager`, `AudioManager`) exists to handle global game state and resources.
- **Example Implementation**: A `GameManager` class that manages game state and progression, implemented as a singleton.

### Command Pattern
- **Purpose**: Encapsulate player inputs and actions (e.g., movement, attacking) as command objects, allowing for features like undo/redo or action queuing.
- **Example Implementation**: `MoveCommand` and `AttackCommand` classes that handle player inputs.

### State Pattern
- **Purpose**: Use a state machine to manage different states of game entities (e.g., player, enemies) and their behaviors (e.g., idle, attacking).
- **Example Implementation**: A `StateMachine` class for managing enemy states such as `IdleState`, `PatrolState`, and `AttackState`.

### Observer Pattern
- **Purpose**: Implement a system where game components (e.g., UI elements) react to changes in game state (e.g., player health) without tight coupling.
- **Example Implementation**: A `HealthComponent` that triggers an `OnHealthChanged` event, which UI elements subscribe to.

### Unity’s New Input System Integration
- **Purpose**: Utilize Unity's new Input System to manage and process player inputs, enabling more flexible and robust handling of various input devices and configurations.
- **Implementation Details**:
    - **Setup**: Integrate the new Input System package and configure input actions and bindings.
    - **Input Handling**: Replace legacy input handling code with Input System components to capture and process player actions such as movement, attacks, and interactions.
    - **Example Implementation**: Create an `InputManager` class that uses the new Input System to map and process input actions, and then translate these inputs into command objects or direct actions in the game.
