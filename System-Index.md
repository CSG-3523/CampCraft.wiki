
System | Purpose | Key Connections
-- | -- | --
Game Manager | Controls global state | All systems
Player Controller | Player movement & input | Interaction System
Interaction System | Handles world interaction | Resources, Wildlife, Crafting
Survival System | Drives player decisions | Environment, Inventory
Inventory System | Stores items | Crafting, Resources
Crafting System | Enables progression | Inventory
Environment System | Modifies world conditions | Survival, Wildlife
Wildlife AI | Creates dynamic world behavior | Player, Environment
Resource System | Provides materials | Inventory, Crafting
Save/Load System | Persists game state | All systems
