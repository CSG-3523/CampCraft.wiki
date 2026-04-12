# 📦 Item System

## Overview

Items represent all collectible, usable, and craftable objects in _Camp Craft_. They are a core part of the gameplay loop, supporting survival, crafting, exploration, and progression.

Players gather materials from the environment, transform them into useful components, and use them to create tools, equipment, and other gameplay-enhancing objects.

---
## 🔄 Workflow
The _Camp Craft_ item system uses a **two-way data pipeline** between a CSV database and Unity ScriptableObject asset.

### Requirements
-   All items must exist as **ItemData** _(ScriptableObject asset)_ in Unity.
-   The **CSV file is the source of truth** for item data.

#

### Process Direction

| Direction | Input Source            | Output Target                | Purpose                                 |
| --------- | ----------------------- | ---------------------------- | --------------------------------------- |
| Import    | CSV File                | ScriptableObjects (ItemData) | Generate or update item assets in Unity |
| Export    | Unity ScriptableObjects | CSV File                     | Save or update master item database     |

#

### Sync Rules

-   **CSV → Unity** = bulk import via **Data Management System**
-   **Unity → CSV** = export updates via **Data Management System**
-   Individual **ItemData** assets can be synced via **context menu**
-   All sync operations must go through the **Data Management System**

> [!IMPORTANT]
> -   **CSV** = primary source of truth
> -   **ItemID** is _auto-generated_ and must not be edited
> -   ScriptableObjects **must stay synced** with CSV
> -   No manual bypass of the Data Management System


---
## Item Data Structure

All items in _Camp Craft_ follow a standardized data structure:

```
ItemID (auto-generated in Unity)  
ItemName  
Description  
ResourceType  
ItemType  
Rarity  
Icon  
MaxStackSize  
Weight  
Value
```

### Field Descriptions
| Field           | Description |
|-----------------|-----------------------------------------------------------------------------------------|
| **ItemID**      | A unique identifier automatically generated in Unity. Not manually assigned in the CSV. |
| **ItemName**    | The display name of the item shown to the player. |
| **Description** | A short, flavorful explanation of the item. Provides context and tone. |
| **ResourceType**| Defines the origin or production state of the item (how the item is obtained or created). |
| **ItemType**    | Defines the gameplay role of the item (what the item does). |
| **Rarity**      | Indicates how common or rare the item is in the game world. |
| **Icon**        | Reference to the item’s visual representation in UI. |
| **MaxStackSize**| The maximum number of this item that can exist in a single inventory slot. |
| **Weight**      | The amount this item contributes to the player’s inventory capacity (abstract unit, not pounds or kilograms). |
| **Value**       | A numeric representation of the item’s worth (used for balancing, trading, or crafting). |

---
# 🏭 Resource Types (Origin / Production)

Items are also categorized by how they are **obtained or created**:
```csharp
public enum ResourceType
{
    None,   // Not a resource (default for tools, equipment, etc.)
    Raw,    // Gathered directly from the environment
    Crafted // Created by processing or combining other items
}
```

### Resource Definitions

| Category | Role                | Description                                                                     |
| -------- | ------------------- | ------------------------------------------------------------------------------- |
| **Raw**      | Gathered materials  | Materials collected directly from the environment (e.g., sticks, stone, fiber). |
| **Crafted**  | Processed materials | Materials or items created through crafting (e.g., rope, planks, bandages).     |
| **None**     | Not a resource      | Items that are not considered materials (e.g., tools, equipment, artifacts).    |

---
## Item Types

Items are categorized using the following enum:
```csharp
public enum ItemType  
{  
    Tool,  
    Equipment,  
    Consumable,  
    Utility,  
    QuestItem,  
    Artifact  
}
```

### Type Definitions
Each item type serves a purpose in the gameplay loop:
| Category   | Role              | Description                                                             |
| ---------- | ----------------- | ----------------------------------------------------------------------- |
| **Tool**       | Enables actions   | Items used to perform actions (e.g., axe, knife).                       |
| **Equipment**  | Passive bonuses   | Items that provide passive benefits when equipped (e.g., backpack).     |
| **Consumable** | Temporary effects | Items that are used and depleted (e.g., food, bandages).                |
| **Utility**    | Interaction tools | Items used for interaction or environmental manipulation (e.g., torch). |
| **QuestItem**  | Progression       | Items used for progression or objectives.                               |
| **Artifact**   | Rare/special      | Rare or special items with unique significance.                         |

---


## Rarity System

Rarity defines how frequently an item appears and its relative importance.

```csharp
public enum Rarity  
{  
    Common,  
    Uncommon,  
    Rare,  
    Epic,  
    Legendary  
}
```

### Rarity Definitions

| Rarity     | Description |
|------------|-------------|
| **Common**     | Frequently found. Forms the foundation of gameplay. |
| **Uncommon**   | Slightly harder to obtain. Requires some effort. |
| **Rare**       | Found through exploration or specific conditions. |
| **Epic**       | High-value items with limited availability. |
| **Legendary**  | Extremely rare and significant items. |

---

## Weight System

Weight is an **abstract gameplay unit**, not tied to real-world measurements like pounds or kilograms.

>[!IMPORTANT]
> _**Weight** represents how much an item contributes to inventory capacity._
>

### Key Principles

-   Higher weight = more inventory impact
-   Lower weight = easier to carry in large quantities
-   Used to balance player decision-making

### Example
| Item  | Weight |
|-------|--------|
| Stick | 0.1    |
| Stone | 0.3    |
| Axe   | 2.5    |

---
## Stack System

The stack system controls how items are grouped in inventory.

> [!IMPORTANT]
> _**MaxStackSize** defines how many of the same item can occupy a single inventory slot._
>

### Design Guidelines

-   Small items → large stack sizes (e.g., berries = 20+)
-   Large items → small stack sizes (e.g., tools = 1)
-   Encourages inventory management decisions