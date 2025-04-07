# ObjectDescriptor and GameObjectBaseClass Specification

## ObjectDescriptor (Data Table Row Structure)

The `ObjectDescriptor` structure defines the metadata and instantiation rules for all in-game objects managed by the Object Management System. This data drives dynamic loading and spawning.

### Fields:

- **Name (FName)**: Primary key and unique identifier (e.g., `GO_StonePickaxe`)
- **DisplayName (FText)**: Human-readable name (e.g., “Stone Pickaxe”)
- **BlueprintName (FName, optional)**: Optional override for the derived Blueprint class name if it differs from `GO_<Name>`
- **Tags (FGameplayTagContainer)**: Descriptive tags for categorization, filtering, and interactions (e.g., `Tool.Mining`, `Item.Equipable`)
- **Craftable (bool)**: Whether this item can be crafted.
- **DefaultStackSize (int32)**: Stack size to use if not overridden.
- **DefaultWeight (float)**: Used by inventory weight calculations.
- **MaxStackSize (int32)**: Cap on how many can stack.
- **IsPlaceable (bool)**: Whether this item can be placed in-world.
- **Icon (SoftObjectPath)**: Reference to a UI image or texture.
- **Category (FName)**: Optional grouping identifier for UI/filters.

## GameObjectBaseClass (Abstract Base Blueprintable Class)

This class defines the interface and common features of any in-game object that can exist in world or inventory and be managed by the Object Management System.

### Must Inherit:

- Base class: `AActor` or `UObject` depending on object behavior.
- Implements the following features:

### Required Interfaces or Functions:

- `GetObjectId(): FName`  
  Returns the matching ObjectDescriptor Name.

- `GetDisplayName(): FText`  
  Returns localized user-facing name.

- `GetWeight(): float`  
  Current weight (could be static or dynamic).

- `GetStackLimit(): int32`  
  How many units can stack together.

- `GetTags(): FGameplayTagContainer`  
  Object category, behavior, equipment rules, etc.

- `GetIcon(): UTexture2D* or SoftReference`  
  Optional reference to a UI display icon.

- `SaveState(): FObjectSaveData`  
  Returns a serializable struct describing its internal state (optional override).

- `LoadState(data: FObjectSaveData)`  
  Loads internal state from saved data (optional override).

- `OnBeginLife(bool bNewObject)`  
  Lifecycle initialization when spawned or loaded.

### Optional Virtual Functions:

- `CanStackWith(GameObjectBaseClass* Other): bool`  
  Custom logic to determine stack compatibility.

- `IsPlaceable(): bool`  
  Can this object be placed in world?

- `GetMesh(): UStaticMeshComponent*`  
  Access to world mesh or 3D representation.

---

This design ensures a clean separation between data-driven setup (`ObjectDescriptor`) and runtime behavior (`GameObjectBaseClass`), enabling flexibility, extensibility, and dynamic spawning while keeping all logic modular and scalable.
