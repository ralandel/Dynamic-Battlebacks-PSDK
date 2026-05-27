# Battleback System Plugin
**Author:** ralandel

> ⚠️ This plugin is **only compatible with the 3D battle system** (`BATTLE_CAMERA_3D`). It is not designed to work with the classic battleback system.

---

## Overview

Battlebacks are resolved by priority order: `:variable` → `:tag` → `:map` → `:default`

The first matching entry wins.

---

## Creating a Battleback

Inherit from `BattleUI::Battleback3D` and implement `create_graphics` and `resource_path`:

```ruby
module BattleUI
  class MyBattleback < Battleback3D
    def create_graphics
      @background = add_battleback_element('background')
      @ground     = add_battleback_element('ground')
    end

    def resource_path
      'animated_camera/My Battleback/'
    end
  end
end
```

Optionally override `create_animations` to add looping animations. Always call `super` first.

---

## Registering a Battleback

```ruby
BattleUI::BattlebackResolver.register(symbol, klass, reason:, **criteria)
```

Registering the same `symbol` twice replaces the first entry.

### `:variable` — highest priority

Triggered when `$game_variables[Yuki::Var::BATTLEBACK_VARIABLE]` matches `value`.
Set the variable to `0` to deactivate.

```ruby
BattleUI::BattlebackResolver.register(:my_back, MyClass, reason: :variable, value: 10)
```

### `:tag`

Triggered by the player's current system tag, with optional terrain tag.
An entry with both `s_tag` and `terrain_tag` takes precedence over `s_tag` alone.

```ruby
# system tag only
BattleUI::BattlebackResolver.register(:my_back, MyClass, reason: :tag, s_tag: GameData::SystemTags::TGrass)

# system tag + terrain tag (more specific, wins over s_tag-only)
BattleUI::BattlebackResolver.register(:my_back, MyClass, reason: :tag, s_tag: GameData::SystemTags::TGrass, terrain_tag: 2)

# grid-style s_tag [column, row]
BattleUI::BattlebackResolver.register(:my_back, MyClass, reason: :tag, s_tag: [7, 1])

# multiple system tags
BattleUI::BattlebackResolver.register(:my_back, MyClass, reason: :tag, s_tag: [GameData::SystemTags::TGrass, GameData::SystemTags::TCave])
```

### `:map`

Triggered by the current map ID.

```ruby
# single map
BattleUI::BattlebackResolver.register(:my_back, MyClass, reason: :map, map_id: 12)

# multiple maps
BattleUI::BattlebackResolver.register(:my_back, MyClass, reason: :map, map_id: [12, 13, 17])
```

### `:default` — lowest priority

Fallback if nothing else matches. **At least one `:default` entry is required**, otherwise the system raises an error.

```ruby
BattleUI::BattlebackResolver.register(:my_back, MyClass, reason: :default)
```

---

## BATTLEBACK_VARIABLE

The variable index used by the `:variable` strategy is defined in:

```ruby
module Yuki
  module Var
    BATTLEBACK_VARIABLE = 130
  end
end
```

To use a different variable index, patch it in a script loaded **before** `002 BattlebackResolver.rb`:

```ruby
module Yuki
  module Var
    remove_const(:BATTLEBACK_VARIABLE)
    BATTLEBACK_VARIABLE = 145
  end
end
```

`remove_const` is required to suppress Ruby's `already initialized constant` warning.

Use `Yuki::Var::BATTLEBACK_VARIABLE` to reference the index. `Battle::Logic::BattleInfo::BATTLEBACK_VARIABLE` holds the same index value but does **not** read the variable — use `$game_variables[Yuki::Var::BATTLEBACK_VARIABLE]` to get the actual in-game value.

---

## File Loading Order

```
000 Visual3DBackground.rb     ← Yuki::Var::BATTLEBACK_VARIABLE definition
001 BattleBack3D.rb
002 BattlebackResolver.rb
003 BattleLogicHandler.rb
005+                          ← battleback classes + register calls
```

Any file containing `register(...)` must be numbered **after 003**.
