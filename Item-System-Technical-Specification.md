# 📦 Item System Technical Specification

## Overview
The item system in *Steamforge* uses a modular, component-driven architecture. It separates data, behavior, and visuals cleanly through metadata, gameplay tags, and soft asset references. Inheritance is minimal, limited to cases where the Liskov Substitution Principle applies. Behavior is layered on through components like `UItemComponent`, `UCraftableComponent`, and `UPlaceableComponent`.

This document defines:
- Core enumerations
- Data table structures
- JSON formats for mass ingestion
- Naming conventions for asset lookup
- Functional responsibilities of components

---

## 🔠 Enums and Classifications

### `EItemType`
High-level category for inventory filtering, interaction logic, and crafting.
```cpp
UENUM(BlueprintType)
enum class EItemType : uint8 {
    Food, Drink, Tool, Weapon, MagicItem, Furniture, Material, MachinePart,
    Currency, Spell, SummonToken, Blueprint, Book, QuestItem, Key,
    Decorative, Drop, Container, Seed, Abstract
};
```

### `EItemConsumableType`
Describes how an item is consumed.
```cpp
UENUM(BlueprintType)
enum class EItemConsumableType : uint8 {
    None, Eat, Drink, UseOnce, Read, Inject, Absorb
};
```

### `ECraftability`
Whether and how an item is crafted.
```cpp
UENUM(BlueprintType)
enum class ECraftability : uint8 {
    Unique, NonCraftableCommon, Handcrafted, BenchCrafted, MachineCrafted, Hybrid
};
```

### `ECraftingContext`
Defines the environment used to craft an item.
```cpp
UENUM(BlueprintType)
enum class ECraftingContext : uint8 {
    None, Inventory, BasicWorkbench, SteamForgeBench, AlchemyStove,
    ArcEngraver, FabricatorEngine, MysticLoom, RitualCircle
};
```

---

## 📋 Metadata and Recipes

### `FItemTypeMatrixRow` (Data Table)
Defines default behavior by `EItemType`.
```cpp
USTRUCT(BlueprintType)
struct FItemTypeMatrixRow : public FTableRowBase {
    GENERATED_BODY();

    UPROPERTY(EditAnywhere, BlueprintReadWrite) EItemType ItemType;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) bool bTangible;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) EItemConsumableType ConsumableType;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) bool bUsable;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) bool bPlaceable;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) bool bFunctional;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) bool bStatic;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FText Notes;
};
```
#### JSON Example
```json
{
  "ItemType": "Food",
  "bTangible": true,
  "ConsumableType": "Eat",
  "bUsable": true,
  "bPlaceable": false,
  "bFunctional": false,
  "bStatic": false,
  "Notes": "Used to restore hunger and stamina."
}
```

---

### `FCraftingRecipe` (Data Table)
Defines ingredient-to-product crafting logic.
```cpp
USTRUCT(BlueprintType)
struct FCraftingRecipe : public FTableRowBase {
    GENERATED_BODY();

    UPROPERTY(EditAnywhere, BlueprintReadWrite) FName RecipeID;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) ECraftability Craftability;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) ECraftingContext CraftingContext;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) TArray<FName> RequiredItemIDs;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) TArray<int32> RequiredQuantities;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FName OutputItemID;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) int32 OutputQuantity;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FGameplayTagContainer CraftingTags;
};
```
#### JSON Example
```json
{
  "RecipeID": "SteamHammerRecipe01",
  "Craftability": "MachineCrafted",
  "CraftingContext": "SteamForgeBench",
  "RequiredItemIDs": ["Gear_Steel", "Core_Steam"],
  "RequiredQuantities": [2, 1],
  "OutputItemID": "SteamHammer_001",
  "OutputQuantity": 1,
  "CraftingTags": ["Tag.Crafting.SteamWeapon"]
}
```

---

## 🧾 `FItemMetadata` (Data Table)
Per-instance data defining individual item records.
```cpp
USTRUCT(BlueprintType)
struct FItemMetadata : public FTableRowBase {
    GENERATED_BODY();

    UPROPERTY(EditAnywhere, BlueprintReadWrite) FName ItemID;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FText DisplayName;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FText Description;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) EItemType ItemType;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) FGameplayTagContainer ItemTags;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) ECraftability Craftability;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) ECraftingContext CraftingContext;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) TSoftObjectPtr<UTexture2D> Icon;
    UPROPERTY(EditAnywhere, BlueprintReadWrite) TSoftObjectPtr<UStaticMesh> Mesh;
};
```
#### JSON Example
```json
{
  "ItemID": "wooden_chest_22",
  "DisplayName": "Sturdy Wooden Chest",
  "Description": "A basic container with moderate capacity.",
  "ItemType": "Container",
  "ItemTags": ["Item.Storage.Chest", "Item.Placeable"],
  "Craftability": "BenchCrafted",
  "CraftingContext": "BasicWorkbench",
  "Icon": "/Game/UI/Icons/T_WoodenChest22_Icon.T_WoodenChest22_Icon",
  "Mesh": "/Game/Props/Storage/SM_WoodenChest22.SM_WoodenChest22"
}
```

---

## 🧩 Component System

### `UItemComponent`
- Stores `ItemID`
- Loads `FItemMetadata`
- Exposes common getters (type, tags, icon)

### `UInventoryComponent`
- Manages stackable and unique items
- Supports equip, drop, consume, transfer

### `UCraftableComponent`
- Reads `FCraftingRecipe`
- Performs validation, crafting, and result output

### `UPlaceableComponent`
- World placement
- Orientation and interaction proxy

### Other Planned Components
- `UStackableComponent`
- `UConsumableComponent`
- `UDecayComponent`
- `UEquippableComponent`

Each component is self-contained and can be added to any `AActor`.

---

## 🖼️ Asset Naming Convention

Given `ItemID = wooden_chest_22`:
| Purpose | Asset Path |
|--------|-------------|
| Icon | `T_WoodenChest22_Icon` |
| Static Mesh | `SM_WoodenChest22` |
| Thumbnail | `T_WoodenChest22_Preview` |
| Material Variant | `M_WoodenChest22_Base` |

Soft path references are constructed automatically. Missing assets will fallback to default icons or meshes.

Example (Soft Path):
```cpp
FSoftObjectPath IconPath = FString::Printf(TEXT("Texture2D'/Game/UI/Icons/T_%s_Icon.T_%s_Icon'"), *ItemID, *ItemID);
```

---

## ✅ Summary
This system supports scalable, data-driven item generation and functionality using Unreal’s component architecture and data tables. Each element from visuals to behavior is either inferred from `ItemID` or driven by asset and tag metadata.
