# Getting Started with Steam API Plugin

This guide will walk you through the essential features of the Steam API plugin. The plugin provides a comprehensive integration between Valve's Steam platform APIs and Unreal Engine, giving you access to Steam's rich feature set directly from Blueprints and C++.

## What is the Steam API Plugin?

The Steam API Plugin is a modular integration layer that brings Steam's platform services into Unreal Engine. Rather than wrapping everything into a monolithic interface, the plugin is organized into focused modules, each handling a specific aspect of Steam's functionality:

- **SteamCore** - Foundation module handling Steam initialization and API lifecycle
- **SteamInput** - Complete integration with Steam's universal controller system
- **SteamDebug** - Production-ready debugging and development tools

## Installation

1. **Add the plugin to your project:**
   - Copy the plugin folder to `YourProject/Plugins/SteamAPI/`
   - Open your project in Unreal Engine
   - The plugin should appear in Edit → Plugins → Project

2. **Enable the plugin:**
   - Check the "Enabled" box next to "SteamAPI"
   - Restart the editor when prompted

3. **Verify Steam is running:**
   - The plugin requires the Steam client to be running
   - Your project needs a valid Steam App ID (480 for SpaceWar testing, or your actual App ID)

4. **Module availability:**
   - **SteamCore** - Always enabled, handles Steam initialization
   - **SteamInput** - Automatically enabled with SteamCore
   - **SteamDebug** - Developer tools, available in editor and development builds

---

## Steam Core Module

The SteamCore module provides the foundation for all Steam functionality. It handles initialization, API lifecycle, and ensures Steam is properly connected before other modules attempt to use it.

### Automatic Initialization

SteamCore initializes automatically when your game starts. You don't need to manually initialize Steam - the plugin handles:
- Detecting if Steam is running
- Initializing the Steam API
- Setting up callback processing
- Providing debug output for Steam warnings and errors

### App ID Configuration

Your game needs a Steam App ID to function. During development, you can use Steam's test App ID:

1. Open `Config/DefaultEngine.ini` in your project
2. Add or modify the `[OnlineSubsystemSteam]` section:
   ```ini
   [OnlineSubsystemSteam]
      SteamDevAppId=480
   ```
3. Replace `480` with your actual Steam App ID when you have one

### Restart App If Necessary

Steam can request that your game restart through the Steam client (for example, if launched directly instead of through Steam). The plugin provides a Blueprint function to handle this:

<img alt="image" src="https://github.com/user-attachments/assets/b0c80a12-68be-4551-b781-6c1b6dbaa8ca" />

```
Function: Restart App If Necessary
Inputs:
  - App ID: Your Steam application ID
Returns:
  - Boolean: True if restart was requested, False otherwise

Use when: Called at the very start of your game (BeginPlay in GameMode)
```

**Blueprint Example - Game Mode:**

<img alt="image" src="https://github.com/user-attachments/assets/352cc24d-3524-4dd2-b547-f582022b294a" />

If this returns true, the game will automatically exit. Steam will then relaunch it properly.

---

## Steam Input API

Steam Input is Valve's universal controller API that allows players to configure any controller to work with your game. Instead of hardcoding support for specific controllers, Steam Input lets players bind their preferred controller through Steam's configuration interface, and your game simply reads actions like "Jump" or "Move" regardless of what physical button the player chose.

### Why Steam Input?

**The Traditional Problem:**
- Hardcode Xbox controller support
- Manually add PlayStation support with different button mappings
- Add Switch Pro controller with yet another mapping
- Maintain separate UI icon sets for each platform
- Players stuck with your button choices

**The Steam Input Solution:**
- Define abstract actions ("Jump", "Fire", "Move")
- Steam provides configuration UI for any controller
- Players choose their own button mappings
- Steam provides correct button icons automatically
- New controllers work without game updates

This plugin integrates Steam Input with Unreal Engine's input systems, providing:
- Automatic controller detection and lifecycle management
- Dynamic button prompt widgets that match the player's active controller
- Blueprint and C++ APIs for reading input and managing contexts
- Production-ready debugging tools

### Feature: Adding Input Actions

Actions are the heart of Steam Input - they represent game-specific commands like "Jump", "Fire", or "Menu Navigate" that players bind to their controller buttons.

#### Step 1: Create Your Steam Input Configuration

First, you need to tell Steam what actions exist in your game. This is done through a VDF (Valve Data File) configuration:

<img alt="image" src="https://github.com/user-attachments/assets/2c61b2ea-0764-4597-8962-b9d5ee6de430" />

1. Open Steam in Big Picture Mode
2. Navigate to your game → Manage Game → Controller Configuration
3. Use Steam's Input Configurator to create actions:
   - Digital actions for buttons (e.g., "jump", "fire", "interact")
   - Analog actions for triggers (e.g., "accelerate", "aim_pressure")
   - 2D actions for sticks/pads (e.g., "move", "look", "camera")

4. Save your configuration - Steam stores this as a `.vdf` file

**Example action names:**
```
jump              // Digital - for buttons
accelerate        // Analog - for triggers (0.0 to 1.0)
move              // 2D - for joysticks/trackpads
menu_up           // Digital - for UI navigation
menu_accept       // Digital - for confirming selections
```

**💡 Tip:** Use consistent, descriptive naming. These names appear in your code and in Steam's configuration interface for players.

#### Step 2: Register Actions in Unreal

Once Steam knows about your actions, you register them in Unreal's settings:

<img alt="image" src="https://github.com/user-attachments/assets/ccef5ad5-abe8-41ed-ae87-7031d99cce4d" />

1. Open **Edit → Project Settings → Plugins → Steam Input Settings**

2. In the **Actions** section, add a new array element for each action:
   - **Action Name**: Must match exactly what you named in Steam (e.g., "jump")
   - **Key Type**: Choose based on your action type:
     - `Button` - Digital on/off actions
     - `Analog` - Single-axis pressure-sensitive (triggers)
     - `Joystick` - Two-axis movement (sticks, trackpads)
     - `Mouse Input` - Two-axis pointer-style input

3. After adding actions, you'll see validation status:
   - **Green checkmark (✓)** - Action is valid and has a handle from Steam
   - **Red X (✗)** - Action name doesn't match Steam config or Steam isn't running
   - **Warning (⚠)** - Steam Input API not available

**Example configuration:**

| Action Name | Key Type | Status |
|------------|----------|--------|
| jump | Button | ✓ Valid |
| move | Joystick | ✓ Valid |
| accelerate | Analog | ✓ Valid |
| menu_up | Button | ✓ Valid |

**Validation Features:**
- **Status Icon**: Visual indicator of action validity
- **Status Text**: Descriptive status message
- **Refresh Button**: Re-query Steam for action handles
- **Handle Info** (expanded): Shows raw handle value and Steam availability

#### Step 3: Use Actions in Blueprints

Once registered, Steam Input actions become available as FKey values in Unreal's input system. You can bind them just like keyboard or gamepad inputs:

**Method 1: Enhanced Input (Recommended)**

<img alt="image" src="https://github.com/user-attachments/assets/93f2ad1d-f1d6-4b1f-a046-84e4e7e35593" />

1. Create an Input Action in your Input Mapping Context
2. Bind the Steam action key (it appears in the key picker under "Steam Bindings")
3. Respond to the Input Action in your character/pawn

**Method 2: Traditional Input Bindings**

<img alt="image" src="https://github.com/user-attachments/assets/69fa9f6c-feb6-475b-8809-bde205824217" />

1. Open **Edit → Project Settings → Input**
2. Add an Action Mapping or Axis Mapping
3. Select your Steam action from the key dropdown (under "Steam Bindings" category)

**Blueprint Example - Reading Button Press:**

<img alt="image" src="https://github.com/user-attachments/assets/7c37fa55-560a-4587-8c17-b747faa5e314" />

The key advantage: players configure *which button* triggers "jump" in Steam, but your game always receives a "jump" action regardless of their choice.

---

### Feature: Button Prompt Widgets

One of Steam Input's killer features is dynamic button prompts - UI elements that automatically show the correct button icon for whatever controller the player is using.

#### The Problem This Solves

**Traditional approach:**
- Hardcode "Press A to Jump" (wrong if player uses PlayStation controller)
- Maintain separate textures for Xbox, PlayStation, Switch, Steam Deck, etc.
- Manually switch between icon sets when controller changes

**Steam Input approach:**
- Request icon for "jump" action
- Steam provides correct glyph for active controller
- Automatically updates when player switches controllers

#### Using the Button Display Widget

**In UMG:**

1. **Add the widget to your UI:**
   - Open your UMG widget blueprint
   - Add a **Steam Button Display Widget** from the palette (under Steam Input category)

2. **Configure the widget:**

   - **Action Name**: The Steam action to display (e.g., "jump", "menu_accept")
   - **Player Index**: Which player's controller to monitor (0 for player 1)
   - **Display Strategy**: Leave as default, or create custom for multiple buttons
   - **Fallback Brush**: Image to show if Steam Input unavailable

3. **That's it!** The widget automatically:
   - Detects which controller the player is using
   - Loads the appropriate button texture from Steam
   - Updates in real-time if the player switches controllers
   - Shows fallback if Steam is unavailable

**Result for different controllers:**
- Xbox: "Press [A button icon] to Jump"
- PlayStation: "Press [✕ button icon] to Jump"  
- Steam Deck: "Press [A button icon] to Jump"
- Switch Pro: "Press [B button icon] to Jump"

#### Advanced: Custom Display Strategy

If you need multiple buttons in one prompt or custom formatting, create a Blueprint class inheriting from `USteamButtonDisplayStrategy` and override `CreatePromptBrush`:

<img alt="image" src="https://github.com/user-attachments/assets/0557fed6-0847-4e05-a918-00242c9046ea" />

```cpp
// Returns a slate brush for the given action origins
FSlateBrush CreatePromptBrush(
    const TArray<FSteamInputActionOrigin>& ActionOrigins,
    const FSlateBrush& FallbackBrush
)
```

This allows you to:
- Show multiple button options (e.g., "A or X")
- Combine buttons (e.g., "LB + RB")
- Add custom styling or overlays

---

### Feature: Debug Tools - Input Monitor

The Input Monitor is your primary debugging tool during development. It provides real-time visibility into controller state and action configuration.

#### Opening the Debug Window

**Method 1: Editor Menu**

<img alt="image" src="https://github.com/user-attachments/assets/46bd7f2e-9cb8-4792-be33-310519693850" />

1. In the editor, go to **Steam → Input → Key Monitor** in the main menu bar
2. The window opens as a dockable editor tab

**Method 2: Console Command**
```
Steam.OpenDebug Steam.Input.KeyMonitor
```

#### What You Can See

<img alt="image" src="https://github.com/user-attachments/assets/7c880890-cbf1-4bf6-b84f-a1af93be2316" />

The Input Monitor displays:

**1. Controller Selection**
- Dropdown to choose which controller to monitor (Controller 0-15)
- Green text indicates connected controllers
- Yellow text indicates disconnected slots

**2. Connection Status**
- "✓ Controller Connected" (green) - Controller is active
- "✗ Controller Not Connected" (gray) - No controller in this slot

**3. Action Set & Layer Display**
- **Active Action Set**: Currently active context (e.g., "MenuControls", "GameplayControls")
- **Active Layers**: Comma-separated list of active layers (e.g., "inventory_open, dialogue_mode")
- Click dropdowns to change sets/layers in real-time for testing

**4. Action State Table**

| Action Name | Active | Current State |
|------------|--------|---------------|
| jump | ● | Released |
| move | ● | (0.75, -0.23) |
| fire | ● | Pressed |
| menu_back | ○ | --- |

- **Action Name**: Your registered actions
- **Active** (green ●): Action is valid in current action set
- **Active** (gray ○): Action is defined but not in current action set
- **Current State**: 
  - Buttons: "Pressed" (green) or "Released" (yellow)
  - Analog: Current value (0.0 to 1.0)
  - 2D Actions: X and Y values (-1.0 to 1.0)

#### Using the Debug Window

**Testing Action Configuration:**
```
1. Add an action in Steam Input Settings
2. Open Input Monitor
3. Press physical button on controller
4. Verify:
   - Action shows green ● (active in current set)
   - State changes when you press button
   - If red ✗ in settings, check action name matches Steam config
```

**Testing Action Sets:**

```
1. Create multiple action sets in Steam (e.g., "OnFoot", "InVehicle")
2. Open Input Monitor → Action Set dropdown
3. Switch between sets
4. Observe which actions become active (green ●) in each set
```

**Testing Action Layers:**

```
1. Create action set layers in Steam (e.g., "inventory_overlay")
2. Open Input Monitor → Active Layers dropdown
3. Add/remove layers
4. Watch action states override based on layer priority
5. Use ▲/▼ buttons to reorder layer priority
```

**Common Debug Scenarios:**

| Problem | What to Check in Monitor |
|---------|-------------------------|
| Button not responding | Is action showing green ●? Is state changing? |
| Wrong button triggering action | Check Steam config vs action name spelling |
| Action not available in gameplay | Is action in the active Action Set? |
| Joystick always reading zero | Verify KeyType is "Joystick" not "Analog" |

---

### Feature: Function Library - Runtime Control

The Steam Input Function Library provides Blueprint (and C++) functions for runtime control. Here are the essential functions you'll use most:

#### Managing Action Sets

Action Sets represent different control contexts in your game. Think of them like "pages" of controls:
- **"MenuControls"** - UI navigation, confirm/cancel
- **"OnFootControls"** - Movement, jump, interact
- **"VehicleControls"** - Accelerate, brake, steering
- **"InventoryControls"** - Sort, drop, use items

**Activate Action Set (By Name)**

<img alt="image" src="https://github.com/user-attachments/assets/f15535f1-2fbf-4b90-8ead-105523bdead8" />

```
Function: Activate Action Set (By Name)
Inputs:
  - Controller Handle: Which controller (use Get Device ID From Steam ID)
  - Handle Name: Name of action set (e.g., "VehicleControls")
  
Use when: Player enters a new game context
```

**Blueprint Example - Entering Vehicle:**

<img alt="image" src="https://github.com/user-attachments/assets/1e494bd3-de3b-451e-8530-13225e2f9106" />

Now the player's controller responds to vehicle-specific actions instead of on-foot actions.

**Get Action Set For Controller**
```
Function: Get Action Set For Controller
Inputs:
  - Controller Handle: Which controller
Returns: 
  - Current action set handle
  
Use when: Need to check what context player is in
```

**Blueprint Example - Context-Aware Tutorial:**
```
Event: Show Tutorial Prompt
  ↓
[Get Action Set For Controller]
  ↓
[Branch: Is equal to "MenuControls"?]
  - True: Show "Press A to Select"
  - False: Show "Press X to Interact"
```

#### Managing Action Layers

Layers are temporary overrides that sit *on top* of action sets. Think of them like transparent overlays:
- Base: "GameplayControls" (move, jump, shoot)
- Layer: "DialogueActive" (overrides shoot to be "skip dialogue")

**Push Action Layer (By Name)**

<img alt="image" src="https://github.com/user-attachments/assets/92dd2a4d-f654-4986-92ab-ad7ce5354935" />

```
Function: Push Action Layer (By Name)
Inputs:
  - Controller Handle: Which controller
  - Name: Layer name (e.g., "inventory_open")
  
Use when: Adding temporary contextual controls
```

**Blueprint Example - Opening Inventory:**

```
Event: Open Inventory
  ↓
[Get Device ID From Steam ID for Player 0]
  ↓
[Push Action Layer (By Name)]
  - Controller Handle: (from above)
  - Name: "inventory_overlay"
  
Now: "face_button_down" might normally mean "crouch" but now means "drop item"
```

**Remove Action Layer (By Name)**
```
Function: Remove Action Layer (By Name)
Inputs:
  - Controller Handle: Which controller
  - Name: Layer name to remove
  
Use when: Closing temporary context
```

**Blueprint Example - Closing Inventory:**
```
Event: Close Inventory
  ↓
[Remove Action Layer (By Name)]
  - Controller Handle: (from primary player)
  - Name: "inventory_overlay"
  
Now: Controls return to base action set behavior
```

#### Helper Functions

**Is Steam Controller**
```
Function: Is Steam Controller
Inputs:
  - Controller Handle: Device ID to check
Returns:
  - True if managed by Steam Input plugin
  
Use when: Mixing Steam and non-Steam input
```

**Get Device ID From Steam ID**

<img alt="image" src="https://github.com/user-attachments/assets/f8f3d268-19b9-4a8e-9f7e-da1ee2eefcce" />

```
Function: Get Device ID From Steam ID
Inputs:
  - Input Handle: Steam's internal controller ID
Returns:
  - Unreal's FInputDeviceId
  
Use when: Converting between Steam and Unreal IDs
```

**Get Action Handle**
```
Function: Get Action Handle
Inputs:
  - Action Name: Name of action (e.g., "jump")
Returns:
  - Handle for querying Steam about this action
  
Use when: Need low-level Steam API access
```

#### Practical Blueprint Pattern: Game State Management

Here's a complete pattern for managing control contexts in a typical game:

```
=== Character Blueprint ===

Event: Begin Play
  ↓
[Get Device ID From Steam ID for Player 0] → Save as "PlayerDevice"
  ↓
[Activate Action Set (By Name)]
  - Controller Handle: PlayerDevice
  - Handle Name: "OnFootControls"

--- 

Event: Enter Vehicle
  ↓
[Activate Action Set (By Name)]
  - Controller Handle: PlayerDevice
  - Handle Name: "VehicleControls"

---

Event: Open Pause Menu
  ↓
[Push Action Layer (By Name)]
  - Controller Handle: PlayerDevice
  - Name: "menu_layer"
  
(Note: Doesn't change base controls, just overlays menu actions)

---

Event: Close Pause Menu
  ↓
[Remove Action Layer (By Name)]
  - Controller Handle: PlayerDevice
  - Name: "menu_layer"

---

Event: Exit Vehicle
  ↓
[Activate Action Set (By Name)]
  - Controller Handle: PlayerDevice
  - Handle Name: "OnFootControls"
```

#### Action Sets vs Layers: When to Use Which?

**Use Action Sets when:**
- Completely different control schemes (walking vs driving)
- Mutually exclusive contexts (can't be on foot AND in vehicle)
- Major game mode changes

**Use Layers when:**
- Adding temporary controls (inventory overlay)
- Context-sensitive overrides (dialogue system)
- Stackable modifiers (building mode + radial menu)
- Want to preserve base controls underneath

**Example Hierarchy:**
```
Action Set: "GameplayControls" (base)
  + Layer: "inventory_open" (overrides some buttons)
  + Layer: "weapon_wheel_active" (overrides more buttons)
  
When you close weapon wheel:
  - Remove "weapon_wheel_active" layer
  - "inventory_open" layer still active
  - Some buttons still overridden, others return to base
```

---

## Quick Reference: Common Workflows

### Adding a New Action
1. Define in Steam Input Configurator (Big Picture Mode)
2. Add to Project Settings → Steam Input Settings → Actions
3. Verify green ✓ in settings
4. Test in Input Monitor
5. Bind in your input mappings

### Switching Game Contexts
1. Define action sets in Steam ("MenuControls", "GameplayControls")
2. Call `Activate Action Set (By Name)` when context changes
3. Verify in Input Monitor that correct actions are active

### Adding Temporary Controls
1. Define action layer in Steam
2. Call `Push Action Layer (By Name)` when context activates
3. Call `Remove Action Layer (By Name)` when context closes
4. Stack multiple layers if needed

### Debugging Action Not Working
1. Open Input Monitor
2. Check if action has green ● (active)
3. Press button on controller - does state change?
4. If no ●: wrong action set or name mismatch
5. If no state change: Steam config doesn't bind that button to this action

---

## Next Steps

Now that you understand the basics of the Steam API plugin:

- **Core Concepts** - Learn Steam Input's philosophy and why it uses external configuration
- **Action Configuration** - Deep dive into creating robust Steam Input configs
- **UI Integration** - Advanced button prompt techniques and Slate navigation
- **API Reference** - Complete function and class documentation

The key insight: **Steam Input separates what actions exist (your code) from which buttons trigger them (player's Steam config)**. This guide covered the "what" - the player handles the "which" through Steam's interface.

As more Steam API features are added to the plugin (achievements, matchmaking, cloud saves, etc.), each will receive its own section in this guide with the same hands-on approach.