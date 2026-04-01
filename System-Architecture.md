## Architectural Approach

The game uses a **system-based architecture**, in which functionality is partitioned into modular systems that communicate via shared data and events. Each major gameplay system operates independently, allowing for flexible development and testing, **while still reacting to changes in other systems during gameplay**.

## System Relationships (High-Level)

_Camp Craft_ is built on a **network of interacting systems**:

-   The **Player Controller** enables exploration and interaction
-   The **Interaction System** translates player input into world actions
-   These actions feed into:
    -   The **Resource System** (gathering materials)
    -   The **Wildlife System** (triggering behaviors)
-   Gathered resources feed into the **Inventory System**
-   The **Crafting System** transforms resources into tools and upgrades
    -   Crafted items can be influenced by environmental conditions, e.g., a campfire may extinguish in the rain
-   Tools enhance future exploration and survival efficiency
-   The **Survival System** continuously pressures the player to make decisions
-   The **Environment System** modifies gameplay through time-of-day and weather, affecting both player and world systems

This design ensures that **systems remain modular for maintainability**, yet the gameplay world feels **dynamic and responsive**, with systems influencing one another in meaningful ways.

---

## Core Systems

### Game Manager

The Game Manager acts as the central coordinator of global state. It tracks time progression, manages pausing, and ensures system updates are in sync.
#

### UI Management
![UI Management System](https://github.com/CSG-3523/CampCraft/tree/main/docs/imgs/campcraft-system-uiManagment.png)
#
### Player Controller

Handles movement, camera control, and player-facing interactions. It acts as the bridge between player input and world systems.
#
### Interaction System

This system determines _what the player is interacting with_ and _what action is performed_. It uses proximity checks and object interfaces to standardize interactions across all objects.
#
### Survival System

Tracks player needs (hunger, thirst, warmth, stamina) and applies **soft penalties** rather than hard failure states. This reinforces the game’s low-stress design.
#
### Inventory System

Manages item storage, stacking, and usage. It serves as the central hub connecting resource gathering and crafting.
#
### Crafting System

Uses a recipe-based structure to convert resources into tools and upgrades. Crafting progression is tied to player exploration and resource discovery.
#
### Environment System

Controls the day/night cycle and weather. These elements influence visibility, survival conditions, and wildlife behavior.
#
### Wildlife AI System

Implements behavior-driven animals that react to the player. Instead of combat, interactions are based on proximity, player actions, and environmental context.
#
### Save/Load System

Ensures persistence of player progress, inventory, and world state, allowing for long-term progression.


---
|System | Direct Reference (Hard) | Interface/Contract (Soft) | Event Bus (Blind)
-- | -- | -- | --
Inventory | ItemAsset (SO) | IManagedUI, IDataPersistence | OnItemAdded
Player | None | IInteractable, IManagedUI (HUD) | OnStaminaChanged
UI Manager | UIAssetData | IManagedUI | OnStateChanged
Resources | None | ICollectable | OnWeatherChanged
Survival | None | IManagedUI, IDataPersistence | OnItemConsumed
