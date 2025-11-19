# CLAUDE.md - AI Assistant Guide for Shatterblade

**Purpose**: This document provides AI assistants (like Claude) with comprehensive guidance on the Shatterblade codebase structure, development workflows, conventions, and best practices.

**Last Updated**: 2025-11-19
**Project Version**: 1.0.0.0 (Beta 13)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Key Concepts](#key-concepts)
4. [Development Workflow](#development-workflow)
5. [Coding Conventions](#coding-conventions)
6. [Common Tasks](#common-tasks)
7. [Architecture Patterns](#architecture-patterns)
8. [Testing Guidelines](#testing-guidelines)
9. [Troubleshooting](#troubleshooting)
10. [AI Assistant Tips](#ai-assistant-tips)

---

## Project Overview

### What is Shatterblade?

Shatterblade is a C# Unity mod for the VR game "Blade & Sorcery" that implements a sophisticated modular weapon system. The weapon consists of 15 independently-controlled blade parts that can form different configurations (modes) based on player input.

### Technology Stack

- **Language**: C# 7.3 (.NET Framework 4.7.2)
- **Engine**: Unity (via Blade & Sorcery SDK)
- **Build System**: MSBuild
- **Key Libraries**: ThunderRoad, UnityEngine, Newtonsoft.Json

### Repository Type

- **Code-only repository**: Assets (models, textures, effects) are NOT included
- **Build requires**: Blade & Sorcery SDK installation
- **Distribution**: Via Nexusmods as compiled DLL + asset package

---

## Codebase Structure

### File Organization

```
shatterblade/
├── Core System Files
│   ├── Shatterblade.cs           # Main weapon controller (465 lines)
│   ├── BladePart.cs              # Individual part logic (458 lines)
│   ├── Utils.cs                  # Extensions & utilities (638 lines)
│   └── Annotation.cs             # Tutorial system (114 lines)
│
├── Mode System
│   ├── Modes/
│   │   ├── Base Classes
│   │   │   ├── GrabbedShardMode.cs    # Base for grab-triggered modes
│   │   │   └── SpellMode.cs           # Base for spell-triggered modes
│   │   │
│   │   ├── Combat Modes
│   │   │   ├── SwordMode.cs           # Default sword configuration
│   │   │   ├── ShieldMode.cs          # Defensive shield
│   │   │   └── ExpandedMode.cs        # Wide sweeping formation
│   │   │
│   │   ├── Projectile Modes
│   │   │   ├── CannonMode.cs          # Projectile launcher
│   │   │   └── SwarmMode.cs           # Swarm attack (WIP)
│   │   │
│   │   ├── Spell Modes
│   │   │   ├── LightningMode.cs       # Lightning weapon
│   │   │   ├── FlamethrowerMode.cs    # Fire weapon
│   │   │   └── GravityMode.cs         # Gravity weapon
│   │   │
│   │   └── Tool Modes
│   │       └── CircularSawMode.cs     # Spinning saw
│
├── Support Files
│   ├── ConfigurableJointExtensions.cs # Physics helpers
│   ├── Properties/AssemblyInfo.cs     # Version metadata
│   ├── README.md                      # Public documentation
│   └── UPDATES.md                     # Comprehensive analysis
│
└── Build Configuration
    ├── Shatterblade.csproj            # MSBuild project
    ├── Shatterblade.sln               # Visual Studio solution
    └── .gitignore                     # Git ignore rules
```

### Key Files by Purpose

| Purpose | Primary File | Supporting Files |
|---------|--------------|------------------|
| Weapon Control | `Shatterblade.cs` | - |
| Part Physics | `BladePart.cs` | `ConfigurableJointExtensions.cs` |
| Mode System | `BladeMode` (in Shatterblade.cs) | All files in `Modes/` |
| Utilities | `Utils.cs` | - |
| Tutorial | `Annotation.cs` | - |
| Build | `Shatterblade.csproj` | `Shatterblade.sln` |

---

## Key Concepts

### 1. The Part System

**Concept**: Each blade shard is a separate Unity Item with its own physics

**Key Classes**:
- `BladePart`: Component attached to each shard Item
- `Shatterblade.parts`: List of all 15 parts
- `Shatterblade.rbMap`: Dictionary mapping Rigidbody → BladePart
- `Shatterblade.partMap`: Dictionary mapping BladePart → Rigidbody

**Part States**:
```csharp
public enum PartState {
    Free,        // Part is detached, physics-driven
    Reforming,   // Part is moving toward target position
    Locked       // Part is locked to sword handle
}
```

**State Transitions**:
- `Free` → `Reforming`: When `Reform()` is called
- `Reforming` → `Locked`: When part reaches target position
- `Locked` → `Free`: When `Detach()` is called

### 2. The Mode System

**Concept**: Modes define how the blade behaves and how parts are positioned

**Base Class**: `BladeMode` (abstract class in Shatterblade.cs)

**Mode Lifecycle**:
1. `Test()` - Called every frame to check if mode should activate
2. `Enter()` - Called once when mode becomes active
3. `Update()` - Called every frame while mode is active
4. `Exit()` - Called once when mode is deactivated

**Mode Selection**:
- Modes are tested in priority order (highest to lowest)
- First mode with `Test()` returning `true` is activated
- Default priority: -1 (custom modes can override)

**Mode Types**:

```csharp
BladeMode (abstract)
    ├── SwordMode - Always-on default mode
    ├── ExpandedMode - Button-triggered expanded formation
    ├── ShieldMode - Two-button defensive mode
    └── GrabbedShardMode (abstract)
        ├── Triggered when specific shard is grabbed
        ├── CannonMode - Grab shard #10
        ├── CircularSawMode - Grab shard #12
        ├── SwarmMode - Grab shard #13
        └── SpellMode<T> (generic)
            ├── Requires specific spell equipped
            ├── LightningMode - Lightning spell + shard #11
            ├── FlamethrowerMode - Fire spell + shard #11
            └── GravityMode - Gravity spell + shard #11
```

### 3. The Physics System

**Joints**: Parts use `ConfigurableJoint` to track target positions

**Key Parameters**:
- `positionSpring`: 2000 (how strongly parts pull toward target)
- `positionDamper`: 20-120 (varies by distance, reduces oscillation)
- `maximumForce`: 100 (configurable via module)

**Physics Lifecycle**:
1. Part spawns → Joint created → Part begins reforming
2. Part reaches target → State changes to Locked
3. Part detached → Joint destroyed → Part becomes Free

**Collision Management**:
- Parts ignore collisions with each other
- Parts ignore collisions with the main handle
- Parts ignore collisions with holding hand
- Collision re-enabled 0.5s after ungrab

### 4. The Tutorial System

**Concept**: 3D text labels that guide players

**Component**: `Annotation` class

**Features**:
- Billboard rendering (always faces camera)
- Line renderer connecting label to target
- Dynamic positioning based on hand/target position
- Conditional visibility (only shown on tutorial blade)
- Button text replacement (`[[BUTTON]]` → controller-specific text)

**Annotation Types**:
- Handle annotations (on sword handle)
- Shard annotations (on specific shards)
- Hand annotations (on player's other hand)

---

## Development Workflow

### Setting Up Development Environment

1. **Install Prerequisites**:
   - Visual Studio 2017+ or Rider
   - Blade & Sorcery (Steam version)
   - Blade & Sorcery SDK (optional but recommended)

2. **Clone Repository**:
   ```bash
   git clone <repository-url>
   cd shatterblade
   ```

3. **Configure Paths**:
   - Open `Shatterblade.csproj`
   - Update `<Reference>` paths to match your Blade & Sorcery installation
   - Update `<PostBuildEvent>` paths (or comment out)

4. **Build Project**:
   ```bash
   msbuild Shatterblade.sln /p:Configuration=Release
   ```

5. **Deploy** (if PostBuildEvent is configured):
   - DLL auto-copies to game directory
   - Manual: Copy `bin/Release/Shatterblade.dll` to game mods folder

### Making Changes

#### When Modifying Existing Code

1. **Read Documentation**: Check XML comments and this guide
2. **Understand Context**: Read the entire class before changing a method
3. **Preserve Behavior**: Maintain backward compatibility where possible
4. **Test Thoroughly**: VR physics bugs are hard to reproduce

#### When Adding New Features

1. **Plan First**: Document the feature in UPDATES.md (What's Left to Do)
2. **Follow Patterns**: Use existing modes as templates
3. **Add Documentation**: XML comments for all public members
4. **Consider Tutorial**: Will players need guidance?

#### When Fixing Bugs

1. **Reproduce**: Understand the exact steps to trigger the bug
2. **Locate**: Use debugging or logging to find root cause
3. **Fix**: Make minimal changes to address the issue
4. **Verify**: Test fix doesn't break other functionality

### Git Workflow

**Branch Strategy**:
- `main`: Production-ready code
- `develop`: Integration branch for features
- `feature/*`: Individual features
- `bugfix/*`: Bug fixes

**Commit Messages**:
```
Type: Brief description

Detailed explanation of what changed and why.

Fixes #123
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`

**Example**:
```
feat: Add boomerang mode for returning projectiles

Implemented BoomerangMode that extends GrabbedShardMode.
Parts are thrown and automatically return to the player's hand.

- Added BoomerangMode.cs with return trajectory calculation
- Updated Shatterblade.cs to register new mode
- Added tutorial annotations for boomerang controls

Fixes #45
```

---

## Coding Conventions

### C# Style Guide

**Naming Conventions**:
```csharp
// Classes, Methods, Properties: PascalCase
public class BladePart { }
public void SpawnPart(int index) { }
public Item Item { get; set; }

// Fields, Parameters, Local Variables: camelCase
private float lastButtonPress;
public void Fire(Rigidbody round) { }
var targetPosition = Vector3.zero;

// Constants: SCREAMING_SNAKE_CASE
const float BUTTON_TAP_THRESHOLD = 0.3f;
const float LOCKED_DRAG = 0.01f;

// Private Fields: Start with lowercase (no underscore prefix)
private bool isReady;
private List<BladePart> parts;
```

**Bracing**:
```csharp
// Allman style (opening brace on new line)
if (condition)
{
    DoSomething();
}

// Exception: Property getters/setters can be inline
public bool IsLocked => state == PartState.Locked;
```

**Documentation**:
```csharp
/// <summary>
/// Brief description of what this does
/// </summary>
/// <param name="paramName">What this parameter is</param>
/// <returns>What this returns</returns>
public ReturnType MethodName(ParamType paramName)
{
    // Implementation
}
```

### Unity-Specific Patterns

**Component Access**:
```csharp
// Cache components in Start/Init, not Update
private Animator animator;
public void Start()
{
    animator = GetComponentInChildren<Animator>();
}

// DON'T do this in Update():
// GetComponent<Animator>().SetBool(...);  // BAD
```

**Coroutines**:
```csharp
// Use for timed sequences
public IEnumerator ShowCoroutine()
{
    float startTime = Time.time;
    while (Time.time - startTime < duration)
    {
        // Update each frame
        yield return null;  // or: yield return 0;
    }
}

// Start with:
StartCoroutine(ShowCoroutine());
```

**Extension Methods**:
```csharp
// Define in static class (see Utils.cs)
namespace ExtensionMethods
{
    static class ExtensionMethods
    {
        public static Vector3 Palm(this RagdollHand hand)
        {
            return hand.transform.position + hand.PointDir() * 0.1f;
        }
    }
}

// Use:
using ExtensionMethods;
var palmPosition = hand.Palm();
```

### ThunderRoad-Specific Patterns

**Item Loading**:
```csharp
// Async item spawning
Catalog.GetData<ItemData>("ItemId").SpawnAsync(item =>
{
    // Configure item
    item.transform.position = spawnPosition;
});
```

**Damage Application**:
```csharp
var collisionInstance = new CollisionInstance(
    new DamageStruct(DamageType.Energy, damage)
    {
        hitRagdollPart = part,
        recoil = 10f
    })
{
    casterHand = hand.caster,
    impactVelocity = velocity,
    contactPoint = hitPoint,
    contactNormal = normal,
    targetColliderGroup = part.colliderGroup
};
part.ragdoll.creature.Damage(collisionInstance);
```

**Effect Spawning**:
```csharp
var effect = Catalog.GetData<EffectData>("EffectId")
    .Spawn(position, rotation);
effect.SetSource(sourceTransform);
effect.SetTarget(targetTransform);
effect.Play();
```

---

## Common Tasks

### Task 1: Creating a New Mode

**Use Case**: Adding a new weapon configuration

**Steps**:

1. **Decide Mode Type**:
   - Simple mode? Extend `BladeMode`
   - Grab-triggered? Extend `GrabbedShardMode`
   - Spell-required? Extend `SpellMode<T>`

2. **Create Mode Class**:

```csharp
using UnityEngine;
using ThunderRoad;
using ExtensionMethods;

namespace Shatterblade.Modes
{
    class MyNewMode : GrabbedShardMode
    {
        // Which shard triggers this mode?
        public override int TargetPartNum() => 14;

        // Where should parts position themselves?
        public override Vector3 GetPos(int index, Rigidbody rb, BladePart part)
        {
            // Return world position for this part
            return Center() + UpDir() * index * 0.1f;
        }

        // How should parts rotate?
        public override Quaternion GetRot(int index, Rigidbody rb, BladePart part)
        {
            return Quaternion.LookRotation(ForwardDir(), UpDir());
        }

        // Mode activation logic
        public override void Enter(Shatterblade sword)
        {
            base.Enter(sword);
            // Custom initialization
        }

        // Per-frame updates
        public override void Update()
        {
            base.Update();
            // Custom behavior
        }

        // Cleanup
        public override void Exit()
        {
            base.Exit();
            // Custom cleanup
        }
    }
}
```

3. **Register Mode** (if standalone ItemModule):

```csharp
class MyNewMode : BladeMode
{
    public override void OnItemLoaded(Item item)
    {
        base.OnItemLoaded(item);
        if (item.GetComponent<Shatterblade>() is Shatterblade shatterblade)
        {
            shatterblade.RegisterMode(this);
        }
    }

    public override bool Test(Shatterblade sword)
    {
        // Return true when mode should activate
        return /* condition */;
    }
}
```

4. **Compile and Test**:
   - Build project
   - Deploy DLL
   - Test in-game

### Task 2: Modifying Physics Behavior

**Use Case**: Changing how parts move or respond to forces

**Key Locations**:

1. **Joint Configuration** (`BladePart.cs:CreateJoint`):
```csharp
JointDrive posDrive = new JointDrive
{
    positionSpring = 2000,    // Increase for tighter tracking
    positionDamper = 120,     // Increase to reduce oscillation
    maximumForce = sword.module.jointMaxForce
};
```

2. **Drive Factor** (`BladePart.cs:SetDriveFactor`):
```csharp
// Called during reforming to adjust spring strength
public void SetDriveFactor(float factor)
{
    posDrive.positionDamper = Mathf.Lerp(20, 100, factor);
    // Lower values = more responsive but unstable
    // Higher values = smoother but slower
}
```

3. **Per-Mode Modifications** (Override in mode class):
```csharp
public override void JointModifier(ConfigurableJoint joint, BladePart part)
{
    var drive = joint.xDrive;
    drive.positionSpring = 5000;  // Custom spring value
    joint.xDrive = joint.yDrive = joint.zDrive = drive;
}
```

**Testing**:
- Start with small changes (10-20% adjustments)
- Test with varying velocities (slow movements, fast swings)
- Check for oscillation (parts vibrating)
- Verify collision behavior

### Task 3: Adding Tutorial Annotations

**Use Case**: Guiding players on how to use a feature

**Steps**:

1. **Create Annotation** (in mode's `Enter` method):
```csharp
private Annotation myAnnotation;

public override void Enter(Shatterblade sword)
{
    base.Enter(sword);
    myAnnotation = Annotation.CreateAnnotation(
        sword,                          // Shatterblade reference
        targetTransform,                // What to point at
        rotationTarget,                 // Rotation reference
        new Vector3(1, 1, 0)           // Offset from target
    );
}
```

2. **Update Text** (in mode's `Update` method):
```csharp
public override void Update()
{
    base.Update();
    if (someCondition)
    {
        myAnnotation.SetText("Press [[BUTTON]] to activate!");
    }
    else
    {
        myAnnotation.Hide();
    }
}
```

3. **Clean Up** (in mode's `Exit` method):
```csharp
public override void Exit()
{
    myAnnotation?.Destroy();
    base.Exit();
}
```

**Text Formatting**:
- `[[BUTTON]]` → Replaced with controller-specific button name
- `\n` → Line breaks
- Keep text concise (2-3 lines max)

### Task 4: Debugging VR Physics Issues

**Common Issues**:

1. **Parts vibrating/oscillating**:
   - Cause: Spring too strong or damper too weak
   - Fix: Increase `positionDamper` or decrease `positionSpring`

2. **Parts slow to respond**:
   - Cause: Damper too high or spring too weak
   - Fix: Decrease `positionDamper` or increase `positionSpring`

3. **Parts flying away**:
   - Cause: Forces too large or collision issues
   - Fix: Check `maximumForce`, verify collision filtering

4. **Parts not locking**:
   - Cause: Locking distance threshold too small
   - Fix: Check distance/angle thresholds in BladePart.cs:300

**Debugging Tools**:

```csharp
// Add debug logging
Debug.Log($"Part {part.item.itemId} state: {part.state}");
Debug.Log($"Distance to target: {Vector3.Distance(transform.position, targetPoint.position)}");

// Visual debugging (draw lines in scene)
Debug.DrawLine(transform.position, targetPoint.position, Color.red);
Debug.DrawRay(transform.position, ForwardDir(), Color.blue);
```

**Testing Checklist**:
- [ ] Parts spawn correctly
- [ ] Parts reform when expected
- [ ] Parts lock smoothly
- [ ] No collision issues with player
- [ ] No physics explosions (NaN velocities)
- [ ] Performance acceptable (60+ FPS)

### Task 5: Adding Configuration Options

**Use Case**: Making a feature tunable without recompiling

**Current System** (`ShatterbladeModule`):

```csharp
public class ShatterbladeModule : ItemModule
{
    public bool tutorial = false;
    public bool discoMode = false;
    public float damageModifier = 1;
    public float jointMaxForce = 100;

    // These are set in the item's JSON manifest
}
```

**Adding New Option**:

1. **Add field to module**:
```csharp
public float myNewSetting = 10f;
```

2. **Use in code**:
```csharp
float value = sword.module.myNewSetting;
```

3. **Set in JSON manifest** (not in this repo):
```json
{
  "id": "Shatterblade",
  "modules": [
    {
      "type": "Shatterblade.ShatterbladeModule",
      "tutorial": false,
      "discoMode": false,
      "damageModifier": 1.0,
      "jointMaxForce": 100,
      "myNewSetting": 15.0
    }
  ]
}
```

---

## Architecture Patterns

### Pattern 1: State Machine (BladePart)

**Purpose**: Manage part lifecycle states

**Implementation**:
```csharp
public enum PartState { Free, Reforming, Locked }

private PartState state;

// State queries
public bool IsFree() => state == PartState.Free;
public bool IsLocked() => state == PartState.Locked;

// State transitions
public void Detach()
{
    state = PartState.Free;
    // Cleanup
}

public void Reform()
{
    state = PartState.Reforming;
    // Setup
}

// In Update():
if (state == PartState.Reforming && ReachedTarget())
{
    state = PartState.Locked;
    // Lock actions
}
```

**Benefits**:
- Clear state representation
- Easy to debug (log current state)
- Prevents invalid transitions

### Pattern 2: Template Method (BladeMode)

**Purpose**: Define mode structure, allow customization

**Implementation**:
```csharp
public abstract class BladeMode
{
    // Template method (defines lifecycle)
    public void Enter(Shatterblade sword)
    {
        this.sword = sword;
        OnEnter();  // Hook for subclasses
    }

    // Hooks for customization
    protected virtual void OnEnter() { }
    public virtual void Update() { }
    public virtual void Exit() { }

    // Abstract methods (must implement)
    public abstract bool Test(Shatterblade sword);
}

// Usage:
class MyMode : BladeMode
{
    public override bool Test(Shatterblade sword) => /* condition */;
    protected override void OnEnter() { /* custom init */ }
}
```

**Benefits**:
- Consistent mode lifecycle
- Easy to extend
- Common behavior in base class

### Pattern 3: Extension Methods (Utils.cs)

**Purpose**: Add functionality to existing types

**Implementation**:
```csharp
namespace ExtensionMethods
{
    static class ExtensionMethods
    {
        public static Vector3 Palm(this RagdollHand hand)
        {
            return hand.transform.position + hand.PointDir() * 0.1f;
        }

        public static bool IsEmpty(this RagdollHand hand)
        {
            return !hand.caster.isFiring
                && !hand.caster.isMerging
                && hand.grabbedHandle == null;
        }
    }
}

// Usage:
using ExtensionMethods;
if (hand.IsEmpty())
{
    var palmPos = hand.Palm();
}
```

**Benefits**:
- Cleaner code (method chaining)
- Centralized utilities
- Type-specific helpers

### Pattern 4: Observer (Event System)

**Purpose**: React to Unity/ThunderRoad events

**Implementation**:
```csharp
// Subscribe to events in Init:
public void Init()
{
    item.OnDespawnEvent += OnDespawnEvent;
    item.OnGrabEvent += GrabEvent;
    hand.OnGrabEvent += GrabEvent;
}

// Event handlers:
private void OnDespawnEvent()
{
    // Cleanup
}

private void GrabEvent(Side side, Handle handle, ...)
{
    // React to grab
}

// Unsubscribe in cleanup:
private void OnDestroy()
{
    item.OnDespawnEvent -= OnDespawnEvent;
    item.OnGrabEvent -= GrabEvent;
}
```

**Important**: Always unsubscribe to prevent memory leaks!

### Pattern 5: Object Pool (Implicit via Catalog)

**Purpose**: Reuse expensive objects

**Implementation**:
```csharp
// Effects are pooled by the Catalog system
var effect = Catalog.GetData<EffectData>("MyEffect")
    .Spawn(position, rotation);
effect.Play();

// When done:
effect.End();  // Returns to pool, doesn't destroy

// Items are also pooled:
Catalog.GetData<ItemData>("ItemId").SpawnAsync(item =>
{
    // Use item
});

// Despawn returns to pool:
item.Despawn();
```

**Benefits**:
- Reduced GC pressure
- Faster spawn times
- Managed by engine

---

## Testing Guidelines

### Manual Testing Checklist

**Mode Testing**:
- [ ] Mode activates with correct trigger
- [ ] Mode deactivates when condition no longer met
- [ ] Parts position correctly
- [ ] Parts rotate correctly
- [ ] Haptic feedback works
- [ ] Tutorial annotations display correctly
- [ ] No errors in console

**Physics Testing**:
- [ ] Parts reform smoothly
- [ ] Parts lock reliably
- [ ] No jittering or oscillation
- [ ] Collision detection works
- [ ] Throwing works correctly
- [ ] No physics explosions

**Integration Testing**:
- [ ] Works with both hands
- [ ] Works when holstered
- [ ] Works with different spells
- [ ] Works with other mods (basic check)
- [ ] Performance acceptable

### Performance Profiling

**Unity Profiler**:
1. Build with Development build flag
2. Attach Unity Profiler
3. Check:
   - CPU: Shatterblade code < 1ms per frame
   - Memory: No per-frame allocations
   - Physics: Joint count reasonable (<20)

**Common Performance Issues**:
- LINQ in Update loops (cache results)
- GetComponent in Update (cache in Start)
- String allocations (use StringBuilder or cache)
- Excessive raycasts (use layers, reduce frequency)

---

## Troubleshooting

### Build Errors

**Error**: "Cannot find Assembly-CSharp"
- **Cause**: Incorrect path to Blade & Sorcery installation
- **Fix**: Update `<HintPath>` in `.csproj` to correct location

**Error**: "Output directory does not exist"
- **Cause**: PostBuildEvent tries to copy to non-existent directory
- **Fix**: Comment out `<PostBuildEvent>` or create directories

**Error**: ".NET Framework 4.7.2 not found"
- **Cause**: Wrong .NET version installed
- **Fix**: Install .NET Framework 4.7.2 Developer Pack

### Runtime Errors

**Error**: NullReferenceException in BladePart.Update
- **Cause**: Sword reference lost (despawned or destroyed)
- **Fix**: Add null checks, handle despawn events properly

**Error**: Parts flying off at high speed
- **Cause**: Joint forces too high or NaN values
- **Fix**: Add `SafetyClamp()` to velocities, reduce `maximumForce`

**Error**: Mode not activating
- **Cause**: Test() returning false or priority too low
- **Fix**: Debug log Test() conditions, check mode priority

**Error**: Tutorial annotations not showing
- **Cause**: `tutorial` flag not set or annotation destroyed
- **Fix**: Check `sword.isTutorialBlade`, verify Destroy() not called

### Game Crashes

**Symptom**: Game freezes when spawning blade
- **Cause**: Infinite loop or deadlock
- **Fix**: Check for while loops, coroutine issues

**Symptom**: Game crashes on mode switch
- **Cause**: Accessing destroyed objects
- **Fix**: Add null checks, verify Exit() cleanup

**Symptom**: FPS drops severely with blade
- **Cause**: Physics overload or too many effects
- **Fix**: Profile with Unity Profiler, reduce joint count

---

## AI Assistant Tips

### When Helping Users

1. **Understand Intent**:
   - Ask clarifying questions before suggesting code
   - Determine skill level (beginner vs. expert)
   - Identify if they want to modify or extend

2. **Provide Context**:
   - Explain *why* code works this way
   - Reference this document and UPDATES.md
   - Link to related Unity/ThunderRoad documentation

3. **Suggest Best Practices**:
   - Recommend following existing patterns
   - Point out potential issues (performance, physics safety)
   - Encourage testing before committing

4. **Code Examples**:
   - Provide complete, working examples
   - Include necessary using statements
   - Add comments explaining key parts

5. **Warn About Pitfalls**:
   - VR physics are sensitive (small changes = big effects)
   - Always test in VR (not just editor)
   - Asset dependencies (effects, models not in repo)
   - Build path issues (hard-coded paths)

### Common User Requests

**"How do I create a new mode?"**
→ Point to Common Tasks: Task 1
→ Suggest starting with GrabbedShardMode
→ Provide template code from this doc

**"Parts aren't locking properly"**
→ Check BladePart.cs:300 (locking thresholds)
→ Debug log distance and angle to target
→ Verify ShouldLock() and ShouldReform() logic

**"How do I add a configuration option?"**
→ Point to Common Tasks: Task 5
→ Explain module field → JSON manifest flow
→ Note that JSON manifest is not in repo

**"Build fails with path errors"**
→ Point to Troubleshooting: Build Errors
→ Explain need to update .csproj paths
→ Suggest environment variables as better solution

**"How does the mode selection work?"**
→ Explain priority system
→ Show mode hierarchy diagram
→ Describe Test() → Enter() → Update() → Exit() lifecycle

### Code Review Guidelines

**When Reviewing User Code**:

1. **Safety Checks**:
   - [ ] Null checks for Unity objects
   - [ ] SafetyClamp on physics values
   - [ ] Proper event unsubscription
   - [ ] No infinite loops

2. **Performance**:
   - [ ] No LINQ in Update loops
   - [ ] Components cached in Start/Init
   - [ ] Minimal per-frame allocations
   - [ ] Raycasts/SphereCasts reasonable

3. **Style**:
   - [ ] Follows naming conventions
   - [ ] XML documentation on public members
   - [ ] Consistent with existing code
   - [ ] Clear variable names

4. **Functionality**:
   - [ ] Mode lifecycle correct (Test/Enter/Update/Exit)
   - [ ] Physics values reasonable
   - [ ] Tutorial annotations helpful
   - [ ] No conflicts with existing modes

### Suggested Improvements to Codebase

**If User Asks "What Should I Improve?"**:

1. **High Priority**:
   - Fix hard-coded paths in .csproj
   - Complete SwarmMode annotations
   - Add error handling in async operations

2. **Medium Priority**:
   - Extract magic numbers to constants
   - Add unit tests for mode switching
   - Create configuration JSON system

3. **Low Priority**:
   - Increase XML doc coverage to 100%
   - Refactor duplicate code in modes
   - Add performance profiling hooks

4. **New Features**:
   - Boomerang mode (returning projectile)
   - Drill mode (penetrating attack)
   - Whip mode (chain formation)
   - Custom mode API for external mods

---

## Quick Reference

### Key Class Methods

**Shatterblade.cs**:
```csharp
void SpawnPart(int i)                          // Spawn blade part by index (1-15)
void ChangeMode<T>()                           // Switch to mode by type
void ReformParts()                             // Tell all parts to reform
void DetachParts(bool shouldThrow = true)      // Detach all parts
BladePart GetPart(int index)                   // Get part by index
```

**BladePart.cs**:
```csharp
void Reform()                                  // Start reforming to target
void Detach(bool shouldThrow = false)          // Detach from sword
void Attach()                                  // Lock to target position
bool IsLocked()                                // Check if part is locked
```

**GrabbedShardMode.cs**:
```csharp
abstract int TargetPartNum()                   // Which shard triggers mode
abstract Vector3 GetPos(int i, ...)            // Position for part i
abstract Quaternion GetRot(int i, ...)         // Rotation for part i
RagdollHand Hand()                             // Hand holding trigger shard
Vector3 Center()                               // Point in front of hand
```

### Useful Extension Methods (Utils.cs)

```csharp
hand.Palm()                                    // Palm position
hand.PointDir()                                // Direction finger points
hand.ThumbDir()                                // Direction thumb points
hand.IsEmpty()                                 // Is hand free?
hand.IsGripping()                              // Is grip button pressed?
hand.HapticTick(intensity, frequency)          // Vibrate controller

item.PointItemFlyRefAtTarget(target, lerp)    // Aim item at target
item.Depenetrate()                             // Exit penetration state

vector.SafetyClamp()                           // Clamp to safe range
vector.MostlyX/Y/Z()                           // Which axis dominates?

creature.GetHead()                             // Get head part
creature.GetTorso()                            // Get torso part
```

### Important Constants

```csharp
// BladePart.cs
const float BUTTON_TAP_THRESHOLD = 0.3f;       // Tap vs hold time
const float LOCKED_DRAG = 0.01f;               // Drag when locked
const float LOCKED_ANGULAR_DRAG = 0.05f;       // Angular drag when locked

// Physics
positionSpring: 2000                           // Joint spring strength
positionDamper: 20-120                         // Joint damping
maximumForce: 100                              // Joint force limit

// Distances
Lock threshold: 0.1m distance, 10° rotation    // When part locks
Reform start: 6m distance                      // When teleport assist starts
```

### File Line Number References

**Key Methods by Line Number**:

| Method | File | Approx. Line |
|--------|------|--------------|
| Shatterblade.Init | Shatterblade.cs | 69 |
| Shatterblade.Update | Shatterblade.cs | 263 |
| Shatterblade.ChangeMode | Shatterblade.cs | 231 |
| BladePart.Update | BladePart.cs | 198 |
| BladePart.Reform | BladePart.cs | 363 |
| BladePart.CreateJoint | BladePart.cs | 393 |
| GrabbedShardMode.Update | GrabbedShardMode.cs | 216 |
| BladeMode (abstract) | Shatterblade.cs | 389 |

---

## Conclusion

This guide provides AI assistants with comprehensive knowledge of the Shatterblade codebase. Use it to:

- **Answer Questions**: Reference specific sections for user queries
- **Suggest Code**: Provide examples following established patterns
- **Debug Issues**: Use troubleshooting section for common problems
- **Guide Development**: Recommend best practices and conventions
- **Review Code**: Apply code review guidelines for quality

**Remember**: VR physics are sensitive. Always encourage thorough testing and small, incremental changes.

For more detailed analysis, refer to `UPDATES.md`.
For user-facing documentation, refer to `README.md`.

---

**Document Version**: 1.0
**Last Updated**: 2025-11-19
**Maintainer**: Shatterblade Development Team
