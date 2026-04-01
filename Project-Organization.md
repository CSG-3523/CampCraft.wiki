## Folder Convention Standards
_Camp Craft_ uses a **feature-based structure**, organizing the project around systems and responsibilities rather than asset type. Each system or feature groups all related scripts, prefabs, UI, and assets in a single location, improving clarity, maintainability, and scalability.

### Folder Layers & Purpose
|Folder | Purpose | Contents / Examples | Notes
-- | -- | -- | --
**_Core** | Foundation & reusable systems | Base classes, state machines, math utilities, structural patterns | Core systems used across all features; independent of gameplay
**_Shared** | Cross-system communication | Event channels, interfaces, common data definitions | Supports multiple features; enables decoupled communication
**Features** | Individual game systems | Player Controller, Inventory, Crafting, Ability System; includes scripts, prefabs, UI, audio | Top-level feature folder; contains all feature-specific content
**Runtime** | Player-facing game code | Gameplay logic, UI behavior, survival systems, player interactions | Subfolder of each Feature; compiled into final build
**Editor**| Developer tools | Custom inspectors, debugging utilities, level design helpers | Subfolder of each Feature; excluded from final build

>[!IMPORTANT]
> Editor scripts must remain isolated from Runtime folders to avoid build errors.
> 

#
### Example Folder Structure
```
Assets/
  ├── _Core/
  │    └── Runtime/
  │         └── Patterns/
  │              └── Singleton.cs
  │
  ├── _Shared/
  │    └── Channels/
  │         └── StateChangeChannel.asset
  │
  └── Features/
       └── InventorySystem/
            ├── Runtime/
            │    ├── Scripts/
            │    │    └── InventoryController.cs
            │    │
            │    └── UI/
            │         └── InventoryUIBridge.cs
            │
            └── Editor/
                 └── InventoryInspector.cs
```

#

### Naming Convention Standards
| Rule                       | Description                                                                                               | ✅ Good Examples                 | ❌ Bad Examples              |
| -------------------------- | --------------------------------------------------------------------------------------------------------- | -------------------------------- | --------------------------------------- |
| **No Spaces**              | File and folder names should never contain spaces to avoid issues with version control and build systems. | `InventorySystem`                | ❌ `my inventory system`                   |
| **PascalCase**             | Use PascalCase (UpperCamelCase) for all folders, scripts, and major assets.                               | `InventoryUI`                    | ❌ `inventory_ui`                          |
| **Descriptive Names**      | Names should clearly describe the purpose of the asset or system. Avoid vague or overly short names.      | `InventoryManager`, `PlayerData` | ❌ `Manager`, `Data`                       |
| **Consistent Terminology** | Use the same word consistently across the project for the same concept.                                   | `Item` (used everywhere)         | ❌ `Item`, `Object`, `Thing` (mixed usage) |

# 
### Special Folder Conventions
| Convention                   | Purpose                                                                                    | Example                               |                     
| ---------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------- |
| **Leading Underscore (`_`)** | Forces foundational folders to the top of the project window for visibility and priority.  | `_Core`, `_Shared`                    |
| **Feature Naming**           | Feature folders should represent complete systems, not asset types.                        | `InventorySystem`, `PlayerController` |
| **Avoid Redundancy**         | Do not repeat unnecessary words if the context is already clear from the folder structure. | `InventorySystem/InventoryScripts`    |

---
## Namespace Naming Standards

A **well-designed namespace** communicates both **ownership** and **purpose**. In _Camp Craft_, namespaces follow a **RootIdentifier.Feature.Category** pattern to maintain modularity, clarity, and consistency.

### Namespace Structure
|Segment | Purpose | Example
-- | -- | --
RootIdentifier | Top-level label representing the project, company, or developer; ensures ownership and avoids conflicts | CSG (company) or CampCraft (project-specific)
Feature | Major system or component the code belongs to | Inventory, PlayerController
Category | Conceptual subdivision within a feature; only meaningful categories are included | UI, Editor, Networking

>[!NOTE]
> Folders used purely for organization (e.g., Runtime, Scripts) are not included unless they represent a meaningful conceptual category.
> 

#
### Example Folder → Namespace Mapping
|Folder Path | Class | Namespace
-- | -- | --
_Core/Runtime/Patterns/Singleton.cs | Singleton | CSG.Core
Features/InventorySystem/Runtime/Scripts/InventoryController.cs | InventoryController | CSG.Inventory
Features/InventorySystem/Runtime/UI/InventoryUIBridge.cs | InventoryUIBridge | CSG.Inventory.UI
Features/InventorySystem/Editor/InventoryInspector.cs | InventoryInspector | CSG.Inventory.Editor

#
### Using Directives

-   **Place `using` statements outside the namespace** (common convention).
    -   Improves readability: external dependencies are immediately visible.
    -   Maintains consistency across the codebase.
-   Placement **does not affect compilation or memory usage**.
-   Order `using` statements by: 
    - System namespaces (built-in .NET namespaces)
    - Engine and or Third-party libraries
    - Project specific namespaces

**Example:**
```csharp
using System;
using System.Collections.Generic;

using UnityEngine;

using CSG.Core;

namespace CSG.Inventory.UI
{
    public class InventoryUIBridge : MonoBehaviour
    {
        // Implementation
    }
}
```
#
### Namespace Design Guidelines
|Rule | Guideline
-- | --
Base Structure | RootIdentifier.Feature.Category
Root Identifier | Use project name for single projects, or company/developer name for reusable systems
Hierarchy | Organize from general → specific (left to right)
Folder Alignment | Reflect only meaningful conceptual layers, not every folder
Feature Isolation | Each feature/system should have its own namespace
Clarity & Consistency | Use descriptive names matching project terminology
Case Style | PascalCase for all segments
Using Directives | Place outside the namespace for readability and consistency

#
### Design Rules
-   Do **not** place unrelated systems in the same namespace
-   Avoid vague names like `Utils` unless broadly reusable
-   Do **not** mirror every folder; include only meaningful conceptual layers
-   Do **not** mix multiple features in a single namespace