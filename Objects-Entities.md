## Design Philosophy

All world objects are built using a shared interaction framework. This ensures consistency across gameplay systems.

---

## Entity Categories

### Player

The central actor, composed of multiple systems (movement, survival, inventory).
#
### Resources

Interactive objects that provide materials. They exist in states (available, depleted, regenerating), reinforcing the living world concept.
#
### Wildlife

Autonomous agents driven by behavior systems. They respond dynamically to player presence and environmental conditions.
#
### Camp Structures

Player-built objects that represent progression. These improve survival efficiency and unlock new mechanics.
#
### Items

Abstract representations of resources, tools, and consumables. Items connect all major systems together.