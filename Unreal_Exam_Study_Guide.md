# Unreal Engine Exam — Study Guide (Blueprints)

> Focus areas your teacher gave you:
> 1. **AI** — above all, **how to move characters**
> 2. **Communication between Blueprints** — **Interfaces, Event Dispatchers** and the rest
> 3. Other things seen in class can also appear.

---

## 0. What your teacher's message actually means

| What he said (ES) | What it means |
|---|---|
| "Mañana es el examen de Unreal" | Exam tomorrow (Thu 3 Dec 2026). |
| "Os dejaré toda la tarde pero no es un examen pensado para que dure 5h" | You get the whole afternoon, but the exam is designed to be doable in much less. **Don't panic about time, but don't waste it either.** If something takes you 1 hour, you're probably over-complicating it. |
| "Tened fresco temas de IA" | Know AI well enough to build it from memory. |
| "Sobre todo cómo mover personajes" | **The #1 topic**: making an NPC/enemy walk somewhere (AI MoveTo, NavMesh, patrol, chase, Behavior Tree). |
| "Comunicación entre Blueprints. Interfaces, Event Dispatchers y demás" | **The #2 topic**: how one Blueprint talks to another (references, casting, interfaces, dispatchers, etc.). "Y demás" = also casting, direct references, Get Actor of Class, Game Mode, etc. |
| "Esto no significa que no vayan a entrar otras cosas vistas en clase" | Anything from the course can show up (input, widgets, animation, collisions, spawning, timelines...). See Part C. |

**Reading between the lines:** it's a *practical* exam. You will probably get a project/level and a list of tasks like: "make this enemy patrol between points, chase the player when he gets close, and when the button is pressed the door opens" — which uses **both** AI and communication together. Practice building **small complete systems**, not memorizing theory.

### Exam strategy (very important)
1. **Read the whole statement first**, then do the easy things first.
2. **Save often** (`Ctrl+S`) and **compile** (`Compile` button) after each change.
3. **Test each piece immediately** (Play → check). Don't build 5 systems and then test.
4. Use **`Print String`** everywhere to debug. Delete them at the end.
5. If something doesn't work, check the **Troubleshooting tables** in this guide (NavMesh, Possess, "Accessed None").
6. **Name things clearly**: `BP_Enemy`, `BP_Door`, `BPI_Interact`, `ED_OnDied`... (graders like order).
7. If you get stuck on one task for more than 15–20 minutes, **move on** and come back.

---

# PART A — AI AND MOVING CHARACTERS

## A1. The big picture: who moves whom?

In Unreal, a character does **not** move itself. There's a **Controller** that "drives" a **Pawn/Character**:

```
 PlayerController  ──possesses──►  Character (player)       ← you with keyboard
 AIController      ──possesses──►  Character (enemy/NPC)    ← the AI "brain"
```

- **Pawn**: anything that can be possessed by a controller.
- **Character**: a Pawn with a **Capsule**, **Skeletal Mesh** and **Character Movement Component** (walking, jumping, falling, speed, etc.). **This is what the AI moves.**
- **AIController**: the brain. It issues orders like "go to that location" and can run a **Behavior Tree**.
- **Possess**: the act of a controller taking control of a pawn. **No controller = the AI does nothing.**

### Step by step: make a pawn controlled by AI
1. Create `BP_Enemy` (parent class **Character**). Add mesh, etc.
2. Open `BP_Enemy` → **Class Defaults** (top toolbar) → in Details find:
   - **AI Controller Class** → `AIController` (default) or your own `BP_EnemyAIController`.
   - **Auto Possess AI** → set to **Placed in World or Spawned**.
3. Compile, save.

> ⚠️ **Classic trap:** the default for Auto Possess AI is **Placed in World** only. If you **spawn** the enemy at runtime (`SpawnActor`), it will have no controller → it won't move. Set it to **Placed in World or Spawned**, or use the node **Spawn AI From Class**.

---

## A2. The Navigation Mesh (NavMesh) — without it, nothing moves

The AI needs to know **where it can walk**. That is the NavMesh.

### Step by step
1. Open **Place Actors** panel → **Volumes** → drag **Nav Mesh Bounds Volume** into the level.
2. **Scale it** (R key for scale tool, or Details) so it covers all the walkable area (floor, ramps...).
3. In the viewport press **`P`** → walkable areas show **green**. No green = no NavMesh = AI can't move.
4. If it doesn't update: **Build → Build Paths** (UE5: menu "Build" dropdown).

### Useful extras
| Thing | Use |
|---|---|
| **Nav Modifier Volume** | Mark an area as non-walkable or high cost (avoid water, lava...). |
| **Nav Link Proxy** | Let the AI jump/drop between two NavMesh islands. |
| **Runtime Generation = Dynamic** | *Project Settings → Navigation Mesh → Runtime Generation → Dynamic.* Needed if obstacles/doors **move at runtime** and the NavMesh must update. |
| **Recast NavMesh** actor | Created automatically; settings like agent radius/height live here. |

---

## A3. Example 1 — Enemy moves to the player (the simplest case)

**Goal:** when the game starts, the enemy walks toward the player.

### Step by step
1. In `BP_Enemy` → **Event Graph**.
2. Create this:

```
Event BeginPlay
   │
   ▼
AI MoveTo
   Pawn            = Self
   Target Actor    = Get Player Character (Player Index 0)
   Acceptance Radius = 100
   │
   ├── On Success ──► Print String "Arrived"
   └── On Fail    ──► Print String "Failed"
```

3. Put `BP_Enemy` in the level (not on the NavMesh = fail), press `P` to check NavMesh, hit Play.

### Key facts about `AI MoveTo`
- It's a **latent** node (shown with a clock icon): it takes time to finish, and the exec pins **On Success / On Fail** fire when finished.
- **Acceptance Radius**: how close counts as "arrived" (if 0 it tries to reach the exact point → often fails or jitters).
- With **Target Actor** the path **follows the moving actor** (good for chasing).
- With **Destination** (vector) it goes to a fixed point.
- **Pawn** pin needs a pawn that **has an AI Controller** (see A1).

### `AI MoveTo` vs `Simple Move to Actor/Location`
| | **AI MoveTo** | **Simple Move to Location / Actor** |
|---|---|---|
| Needs | Pawn (with AIController) | Controller reference |
| Latent (has On Success / On Fail) | ✅ Yes | ❌ No (fire and forget) |
| Acceptance radius, options | ✅ Yes | ❌ Basic |
| Use when | You need to know when it finished/failed | Quick and simple order |

> Another way to know when a move finished: in the **AIController** use the event **On Move Completed** (gives `Request ID` and `Movement Result`).

---

## A4. Example 2 — Wander randomly

**Goal:** enemy walks to random spots forever.

### Step by step
1. In `BP_Enemy` Event Graph (⚠️ **not** in a Function — see warning below).
2. Create a **Custom Event** called `MoveToRandomPoint`.

```
Event BeginPlay ──► MoveToRandomPoint (custom event)

Custom Event: MoveToRandomPoint
   │
   ▼
Get Random Reachable Point in Radius
   Origin = Get Actor Location
   Radius = 1500
   │
   ├─ Return Value (bool) ─► Branch
   │        True  ─► AI MoveTo (Pawn=Self, Destination=Random Location, Acceptance Radius=50)
   │                      ├─ On Success ─► Delay 2.0 ─► MoveToRandomPoint
   │                      └─ On Fail    ─► Delay 1.0 ─► MoveToRandomPoint
   │        False ─► Delay 1.0 ─► MoveToRandomPoint
```

### ⚠️ Gotcha: latent nodes can't be inside Functions
`Delay`, `AI MoveTo`, `Timeline`, etc. **only work in the Event Graph** (events/custom events/macros), **not inside Functions**. If you need delays → **Custom Event**.

(Older node name: `Get Random Location in Navigable Radius` — same idea.)

---

## A5. Example 3 — Patrol between points

**Goal:** enemy walks A → B → C → A → B ... forever.

### Step by step
1. **In the level:** place 3–4 **Target Point** actors (Place Actors → search "Target Point") where you want the enemy to walk.
2. In `BP_Enemy`, create variables:
   - `PatrolPoints` → type **Actor (Object Reference)** → **Array** → tick **Instance Editable** (the eye icon / "Editable" checkbox).
   - `CurrentIndex` → **Integer**, default 0.
3. In the level: select the enemy → in Details find `PatrolPoints` → click **+** for each point and **pick the Target Points** (use the eyedropper or the dropdown).
4. Event Graph:

```
Event BeginPlay ──► MoveToNextPoint (custom event)

Custom Event: MoveToNextPoint
   │
   ▼
AI MoveTo
   Pawn = Self
   Target Actor = PatrolPoints [ Get (a copy) CurrentIndex ]
   Acceptance Radius = 50
   │
   └─ On Success ─►
         CurrentIndex = ( CurrentIndex + 1 ) % Length(PatrolPoints)    ← Modulo node
         ─► Delay 1.0 ─► MoveToNextPoint
```

> **Why `%` (Modulo)?** When index reaches `Length`, `% Length` brings it back to 0 → loops forever. Alternative: `Branch (CurrentIndex >= Length)` → set to 0.

> **Hint:** make sure array isn't empty → otherwise `Accessed None`. You can add `Is Valid` / `Length > 0` check.

---

## A6. Example 4 — Chase the player when he's near, return to patrol when he leaves

There are 3 ways. Know at least the first two.

### Method 1: Collision sphere (simple and very common in exams)
1. In `BP_Enemy` add a **Sphere Collision** component → name it `DetectionSphere` → Sphere Radius = 800.
2. Set **Collision Preset** → `OverlapOnlyPawn` (or custom: Overlap with Pawn).
3. Select the component → in Details scroll to **Events** → click **+** on **On Component Begin Overlap** and **On Component End Overlap**.

```
On Component Begin Overlap (DetectionSphere)
   Other Actor ─► Cast To BP_ThirdPersonCharacter   (your player class)
        │ success
        ▼
   Set TargetPlayer = As BP Third Person Character    (variable, Actor ref)
   ─► AI MoveTo (Pawn=Self, Target Actor=TargetPlayer, Acceptance Radius=120)

On Component End Overlap (DetectionSphere)
   Other Actor ─► Cast To player ─► success
        ▼
   Stop Movement (Get AI Controller ─► Stop Movement)   (or Set TargetPlayer = None)
   ─► MoveToNextPoint   (go back to patrol)
```

> Problem: patrol's `On Success` chain and chase's `AI MoveTo` would run **at the same time**. Solution: use a **boolean `IsChasing`** and check it with a Branch before continuing patrol; or call **Stop Movement** first. In a **Behavior Tree** (A7) this is handled for you.

### Method 2: AI Perception (the "proper" AI way — sight)
1. Open (or create) your **AIController** Blueprint (`BP_EnemyAIController`) and set it in `BP_Enemy → AI Controller Class`.
2. In the AIController: **Add Component → AIPerception**.
3. Select the component → Details → **Senses Config → +** → **AI Sight config**. Set:
   - **Sight Radius** 1500, **Lose Sight Radius** 1800, **Peripheral Vision Angle** 90.
   - **Detection by Affiliation** → tick **Detect Neutrals** (⚠️ if none are ticked, the AI sees nothing — the player is "Neutral" by default).
4. Events → **On Target Perception Updated** (Actor, Stimulus):

```
On Target Perception Updated
   Actor ─► Cast To player ─► success
   Stimulus ─► Break AIStimulus ─► Successfully Sensed? (bool)
        ─► Branch
             True  : Set TargetPlayer = Actor ; AI MoveTo (Pawn = Get Controlled Pawn, Target Actor = Actor)
             False : Clear TargetPlayer ; return to patrol
```

> Pawns are auto-registered as sight sources, so no extra setup is needed on the player for **Sight**.

### Method 3: Distance check
`Get Distance To (Actor)` between enemy and player → `Branch (< 800)`. Use a **Set Timer by Event** (e.g., every 0.2 s), **not Event Tick** (cheaper).

### Attacking
When close enough (distance < attack range): **Stop Movement** → play an **Anim Montage** or `Apply Damage` (target = player). Receiver uses `Event AnyDamage` to reduce health.

---

## A7. Example 5 — Behavior Tree + Blackboard (the full AI system)

The Behavior Tree (BT) is a visual decision tree. The Blackboard (BB) is its **memory** (variables).

### Step by step
**1. Create the assets** (Content Browser → right-click → **Artificial Intelligence**):
   - `BB_Enemy` (Blackboard)
   - `BT_Enemy` (Behavior Tree)

**2. Blackboard keys** — open `BB_Enemy` → **New Key**:
   - `TargetActor` → type **Object**, Base Class = **Actor**
   - `PatrolLocation` → type **Vector**

**3. AIController: start the BT**
   `BP_EnemyAIController` → Event Graph:
```
Event BeginPlay  (or Event OnPossess)
   ─► Run Behavior Tree (Asset = BT_Enemy)
```
(`Run Behavior Tree` also initializes the Blackboard that the tree uses — set the Blackboard asset inside `BT_Enemy` in the top-left "Details → Blackboard Asset".)

**4. Feed the Blackboard when the AI sees the player** (in AIController, On Target Perception Updated):
```
Get Blackboard ─► Set Value as Object (Key Name = "TargetActor", Object Value = Actor)   [when sensed]
Get Blackboard ─► Clear Value (Key Name = "TargetActor")                                   [when lost]
```
> Key names are **case-sensitive text** — must match exactly (`TargetActor`).

**5. Build the tree** (`BT_Enemy`):
```
ROOT
 └── Selector                      ← tries children left→right until one succeeds
      ├── Sequence  [Decorator: Blackboard — TargetActor Is Set, Observer Aborts = Both]
      │      └── Move To   (Blackboard Key = TargetActor, Acceptable Radius = 120)
      │
      └── Sequence                 ← patrol branch (runs if the first fails)
             ├── Task: BTTask_FindPatrolPoint   (custom — see below, writes PatrolLocation)
             ├── Move To   (Blackboard Key = PatrolLocation)
             └── Wait 2.0
```

**6. Custom Task** (`BTTask_FindPatrolPoint`, parent = `BTTask_BlueprintBase`):
```
Event Receive Execute AI (Owner Controller, Controlled Pawn)
   ─► Get Random Reachable Point in Radius (Origin = Controlled Pawn → Get Actor Location, Radius = 1500)
   ─► Set Blackboard Value as Vector (Key = PatrolLocation, Value = Random Location)
   ─► Finish Execute (Success = true)
```
> ⚠️ **Always call `Finish Execute`** — otherwise the tree gets stuck on this task forever.

### BT vocabulary
| Node | Meaning |
|---|---|
| **Selector** | "Try children in order, stop at the first one that **succeeds**" (OR) |
| **Sequence** | "Run children in order, stop at the first that **fails**" (AND) |
| **Task** | A leaf action (Move To, Wait, custom) |
| **Decorator** | A condition on a node (e.g., "is TargetActor set?"). **Observer Aborts** = interrupt running nodes when the condition changes. |
| **Service** | Runs periodically while a branch is active (e.g., update the target every 0.5 s) |

---

## A8. Spawning AI characters

```
Spawn AI From Class
   Pawn Class       = BP_Enemy
   Behavior Tree    = BT_Enemy   (optional, runs it automatically)
   Location / Rotation
   No Collision Fail = true/false
```
or the classic way:
```
Spawn Actor From Class (BP_Enemy, Transform, Collision Handling = Always Spawn, Ignore Collisions / Adjust if possible)
   ─► (if it doesn't move) Spawn Default Controller   ← creates and possesses with the AI Controller class
```
Remember **Auto Possess AI = Placed in World or Spawned**.

---

## A9. Movement settings you should know

In **Character Movement Component** (select it in the Components panel):
- **Max Walk Speed** — enemy speed (e.g., 300 patrol, 600 chase). Change at runtime with `Set Max Walk Speed`.
- **Orient Rotation to Movement** ✅ — character turns toward the direction it walks (needed for AI to look good).
- And in **Class Defaults**: **Use Controller Rotation Yaw** ❌ (off) so it doesn't rotate with the controller.
- **Rotation Rate** — how fast it turns.

Facing a target: AIController → `Set Focus (Actor)` / `Set Focal Point (Vector)` / `Clear Focus`.

Animation (Anim Blueprint): `Try Get Pawn Owner` → `Get Velocity` → `Vector Length` = **Speed** → drives the **Blend Space** (Idle ↔ Walk ↔ Run).

---

## A10. Moving things WITHOUT AI (player and objects)

| Need | Node(s) |
|---|---|
| Player walk with keyboard | Input event → **Add Movement Input** (World Direction = forward vector of Control Rotation yaw, Scale = axis value) |
| Camera look | **Add Controller Yaw Input / Pitch Input** |
| Jump | **Jump** / **Stop Jumping** |
| Teleport / set position | **Set Actor Location** / **Set Actor Transform** (tick Sweep to respect collisions) |
| Move by offset | **Add Actor World Offset / Local Offset** |
| Smooth movement (moving platform, door) | **Timeline** (float 0→1) → **Lerp** (Vector A, B) → **Set Actor Location** |
| Rotate a door | Timeline → **Lerp (Rotator)** → **Set Relative Rotation** |
| Push character | **Launch Character** |
| Smooth follow each frame | **VInterp To** / **FInterp To** in Tick |

### Example: sliding door using Timeline
1. `BP_Door` with a `Mesh` component.
2. Create **Custom Event `OpenDoor`** and **`CloseDoor`**.
3. Add **Timeline** node `DoorTL` (double-click → add Float Track, length 1 s, points (0,0) and (1,1)).
4. `OpenDoor` → `DoorTL → Play`; `CloseDoor` → `DoorTL → Reverse`.
5. `DoorTL → Update` → `Lerp (A = ClosedLocation, B = OpenLocation, Alpha = Track value)` → `Set Relative Location (Mesh)`.

---

## A11. AI troubleshooting table

| Symptom | Probable cause | Fix |
|---|---|---|
| Enemy doesn't move at all | No NavMesh | Add **Nav Mesh Bounds Volume**, press **P**, rebuild paths |
| Enemy doesn't move at all | No controller possessing it | **Auto Possess AI = Placed in World or Spawned**; **AI Controller Class** set |
| `AI MoveTo` → On Fail | Target off NavMesh / unreachable / Acceptance radius 0 | Check NavMesh covers destination; use radius 50–100 |
| Moves but slides without turning | Rotation settings | **Orient Rotation to Movement ✅**, **Use Controller Rotation Yaw ❌** |
| Spawned enemy is a statue | Auto Possess only "Placed in World" | Change to "Placed in World or Spawned" or `Spawn Default Controller` |
| "Delay/MoveTo can't be used here" | Latent node in a Function | Use Custom Event in Event Graph |
| AI never sees player | Detect Neutrals not ticked / sight radius small | Tick **Detect Neutrals** in AI Sight config |
| BT does nothing | `Run Behavior Tree` not called / no Blackboard asset on the BT | Call it in AIController BeginPlay/OnPossess; set Blackboard in BT details |
| BT stuck on a custom task | Forgot **Finish Execute** | Always end with Finish Execute (Success) |
| `Accessed None trying to read ...` | A reference variable is empty | Set it (BeginPlay / Instance Editable in level) and use **Is Valid** |
| Door/obstacle moved but AI still goes through | NavMesh static | **Runtime Generation = Dynamic** |

---

# PART B — COMMUNICATION BETWEEN BLUEPRINTS

## B1. The core problem

Each Blueprint is its own separate object. `BP_Button` doesn't automatically know `BP_Door` exists. To make them talk you need **a way to reach the other one**. Unreal gives you several tools — each with different trade-offs.

```
How do I talk to another Blueprint?
 │
 ├─ I have a REFERENCE to it                        → Direct reference (+ Cast if I need its specific variables/functions)
 ├─ I want to ask many different types "do your thing" → INTERFACE
 ├─ I want to ANNOUNCE something and let whoever cares react → EVENT DISPATCHER
 ├─ I need global data (score, game state)          → Game Mode / Game State / Game Instance
 └─ I don't have a reference                        → Overlap/Hit/Trace results, Get Player Character, Get Actor Of Class, Tags
```

---

## B2. Getting a reference (how to "find" the other Blueprint)

| Method | How | When to use | Notes |
|---|---|---|---|
| **Instance Editable variable** | Variable of type `BP_Door` (Object Reference) → tick **Instance Editable** → pick the actor in the level (Details panel) | **Best for level-placed actors that must know each other** (button → door) | Free, fast, set by hand in the level |
| **Expose on Spawn** | Variable → tick **Expose on Spawn** (+ Instance Editable) → pin appears on `Spawn Actor` node | When you spawn something and need to pass info | |
| **Overlap / Hit event** | `Other Actor` output | Trigger boxes, pickups, damage | Gives you a generic `Actor` → Cast it |
| **Line Trace** | `Hit Actor` in Break Hit Result | Interaction ("press E to open") | Generic Actor → use **Interface** or Cast |
| **Get Player Character / Pawn / Controller** | Index 0 | Reach the player from anywhere | Returns generic `Character` → Cast |
| **Get Actor Of Class / Get All Actors Of Class** | Specify class | Quick and dirty, one-time at BeginPlay | ⚠️ Slow if used on Tick; avoid in loops |
| **Get All Actors With Tag** / `Actor Has Tag` | Add Tags in the actor's Details | Identify groups ("Enemy", "Key") | Tag is just text |
| **Get Game Mode / Game Instance / Game State** | + Cast to your class | Global data | |
| **Get Owner / Get Parent / Get Attached Actors** | | Components or attached actors | |
| **Level Blueprint** | Select actor in level → right-click in Level BP → "Create a Reference" | Quick scripted events in one level | Not reusable; avoid for main logic |

---

## B3. Casting

A **Cast** says: *"I have a generic Actor. Is it actually a `BP_Player`? If yes, give it to me as a `BP_Player` so I can use its variables/functions."*

### Step by step: coin pickup
1. `BP_Coin` with a **Sphere Collision**.
2. Select collision → Events → **On Component Begin Overlap**.
3. Graph:
```
On Component Begin Overlap
   Other Actor ─► Cast To BP_ThirdPersonCharacter
        │ Cast Succeeded
        ▼
   As BP Third Person Character ─► Set Coins = Coins + 1     (or call a function on the player)
   ─► Destroy Actor (Self)
        │ Cast Failed ─► (do nothing)
```

### Key facts
- **Cast Failed** pin: it's not that type → ignore/else.
- **Pure cast** (no exec pins, a "?") exists, but the normal one is safer.
- **Cost:** casting creates a **hard reference** (the Blueprint loads the other into memory). Fine for the player; don't chain casts to 20 different Blueprints → use **Interfaces** instead.
- **Don't cast in Tick.** Cast once and **store** the result in a variable.
- **Cast to the *parent* class** to reach many children: casting to `BP_EnemyBase` works for `BP_EnemyZombie` and `BP_EnemyRobot` (inheritance).

---

## B4. Blueprint Interfaces (BPI)

**Idea:** a **contract**: "anyone who implements this interface knows how to respond to function `Interact`". The caller **doesn't need to know the actor's type** — no casting.

> Analogy: pressing the "E" key. The player doesn't care if it's a door, lamp or chest; each one handles `Interact` in its own way.

### Step by step: "Interact" system (door, lamp, chest)

**Step 1 — Create the interface**
- Content Browser → right-click → **Blueprints → Blueprint Interface** → name it `BPI_Interactable`.
- Open it. In **My Blueprint** panel, there's already a function `NewFunction_0` → rename to **`Interact`**.
- Select it → in Details add an **Input**: `Interactor` (type **Actor**).
- (Optional) add a second function `GetInteractText` with an **Output** `Text` (String).
- **Compile & Save.**

> Interfaces have **no logic**, only function definitions (name + inputs/outputs).

**Step 2 — Implement it in each Blueprint (door, lamp, chest...)**
- Open `BP_Door` → toolbar **Class Settings** → Details → **Interfaces → Implemented Interfaces → Add** → choose `BPI_Interactable`.
- Compile. Now, in the **Event Graph** → right-click → search **"Event Interact"** → it appears as an event → add the logic:
```
Event Interact (Interactor)
   ─► FlipFlop ─► A: OpenDoor   B: CloseDoor
```
- In `BP_Lamp`:
```
Event Interact ─► Toggle Visibility (PointLight)
```
- In `BP_Chest`:
```
Event Interact ─► Play Anim Montage / Spawn Actor (Loot) / Print String "You got gold"
```

> **Events vs functions:** an interface function with **no outputs** shows up as an **Event** (right-click in graph). A function **with outputs** appears under **My Blueprint → Interfaces** → double-click → implement it as a **function** (returns a value).

**Step 3 — Call it from the player (no Cast needed)**
```
Input Action Interact (E key, pressed)
   ─► Line Trace By Channel (Start = Camera Location, End = Start + Forward*300)
   ─► Branch (Return Value)
        True ─► Break Hit Result ─► Hit Actor
                 ─► Interact (Message)      ← node with an envelope icon
                      Target     = Hit Actor
                      Interactor = Self
```
- The node **"Interact (Message)"** is the interface call. If the target doesn't implement the interface → **nothing happens** (no error). 
- To check first: **Does Implement Interface** (Interface = BPI_Interactable) → Branch.

### Why Interface is great
- ✅ No hard references / no casting to every class.
- ✅ Works on **completely unrelated** classes (door, lamp, enemy, widget...).
- ✅ Easy to add new interactable types without touching the player.
- ❌ It's **one-to-one** (caller → specific target). It's not for broadcasting to many.

### Another very common interface: damage
`BPI_Damageable` → function `ReceiveHit (Damage: float, Instigator: Actor)`. Enemy, barrel, player each implement it differently (enemy loses HP, barrel explodes...).

---

## B5. Event Dispatchers

**Idea:** the **sender** shouts *"something happened!"*. Any number of **listeners** subscribed (bound) to it react. The sender **doesn't know** who is listening (one-to-many, like YouTube subscribers).

> Analogy: a radio station (dispatcher) broadcasts; whoever tunes in (binds) hears it.

### Step by step: Button opens Door

**Step 1 — Create the dispatcher in the SENDER (`BP_Button`)**
- Open `BP_Button` → **My Blueprint** panel → **Event Dispatchers** → click **+** → name it `OnButtonPressed`.
- (Optional) select it → Details → **Inputs** → add parameters (e.g., `Pressed By` : Actor).

**Step 2 — CALL it in the sender when it should fire**
```
On Component Begin Overlap (ButtonTrigger)
   ─► Cast To player ─► success
   ─► Call OnButtonPressed        ← drag the dispatcher from the panel → choose "Call"
```

**Step 3 — In the LISTENER (`BP_Door`) get a reference to the sender**
- Create variable `LinkedButton` → type **BP_Button (Object Reference)** → tick **Instance Editable**.
- In the **level**: select the door → Details → `LinkedButton` → choose the button actor.

**Step 4 — BIND in the listener (usually BeginPlay)**
```
Event BeginPlay
   ─► LinkedButton ─► Bind Event to OnButtonPressed
                          Event (red pin) ─► drag out → "Add Custom Event" → name: HandleButtonPressed

Custom Event: HandleButtonPressed
   ─► OpenDoor
```
 *(Shortcut: drag `LinkedButton` out → type **"Assign OnButtonPressed"** → it creates the Bind node + custom event together.)*

**Step 5 — Test:** Play, walk onto button, the door opens.

### Dispatcher node cheat sheet
| Node | Use |
|---|---|
| **Call** `[Dispatcher]` | Fire the event (in the sender) |
| **Bind Event to** `[Dispatcher]` | Subscribe a custom event (in the listener) |
| **Assign** `[Dispatcher]` | Bind + create the custom event in one go |
| **Unbind Event from** | Stop listening to that one |
| **Unbind All Events from** | Remove all listeners |

> The custom event's **inputs must match** the dispatcher's inputs (same types/order) — the editor helps by matching the signature when you drag from the red pin.

### Typical pitfalls
1. **Listener has no reference** → `Accessed None` on Bind (variable not set in level / not valid).
2. **Bound too late**: if the dispatcher is called **before** the listener binds (e.g., both in BeginPlay, wrong order), the signal is lost. Bind early; or let the listener ask the current state.
3. **Forgot to call** the dispatcher in the sender.
4. **Forgot to bind** in the listener.
5. If the actor is **destroyed**, unbind to avoid weird behavior (not critical for the exam).

### Dispatcher examples to memorize
- Player **health changes** → HUD widget updates the bar (`OnHealthChanged (NewHealth)`).
- Enemy **dies** → GameMode counts kills (`OnEnemyDied`).
- Pickup **collected** → UI/score updates (`OnCoinCollected`).
- **Button pressed** → one or many doors/lights react.

### Binding from the Level Blueprint (quick way)
Select the actor in the viewport → in **Level Blueprint** right-click → **Add Event for [Actor] → Assign On...** → logic. Works but isn't reusable.

---

## B6. Global communication: Game Mode / Game State / Game Instance / Player Controller

| Class | Lives | Typical contents |
|---|---|---|
| **Game Instance** | Whole game session (survives level changes) | Persistent data: lives, global score, settings |
| **Game Mode** | One level, server only (rules) | Rules: spawn logic, win/lose, which Pawn/HUD to use |
| **Game State** | One level | Replicated game data (score visible to all) |
| **Player Controller** | Per player | Input, creating the HUD widget, UI |
| **HUD / Widget** | | Display only |

How to use: `Get Game Mode` → **Cast To BP_MyGameMode** → call its function / read its variable. `Get Game Instance` → **Cast To BP_MyGameInstance**.

---

## B7. Comparison — which one do I use?

| | **Direct ref / Cast** | **Interface** | **Event Dispatcher** |
|---|---|---|---|
| Direction | A → B (A knows B's type) | A → B (A doesn't know B's type) | A → everybody listening |
| Receivers | 1 | 1 (per call) | 0..N |
| Sender knows receivers? | ✅ Yes (type) | ❌ No (just the interface) | ❌ No |
| Receiver needs a reference to sender? | – | – | ✅ Yes (to bind) |
| Hard dependency | High | Low | Low–Medium |
| Best for | Player ↔ specific systems | "Do this" on many unrelated types (Interact, Damage) | "This happened" notifications (death, pickup, UI updates) |
| Example | Coin → player Coins++ | E on door/lamp/chest | Enemy died → GameMode & HUD |

**Rule of thumb for the exam:**
- *"Command"* (I tell you to do X) → **Interface** (or direct call).
- *"Notification"* (X happened, whoever cares reacts) → **Event Dispatcher**.
- *"I need that specific thing's data and I know its type"* → **Cast / reference**.

---

## B8. Combined exercise — Enemy dies → GameMode counts → HUD updates

This is the kind of mixed task that can appear (AI + communication).

**Goal:** a spawner makes 3 enemies. When all die, show "YOU WIN".

**Step 1 — `BP_Enemy` (sender):**
- Add **Event Dispatcher** `OnEnemyDied`.
- Variable `Health` (float, 100).
- `Event AnyDamage (Damage)` → `Health = Health − Damage` → `Branch (Health <= 0)` → **True:** `Call OnEnemyDied` → `Destroy Actor`.

**Step 2 — `BP_GameMode` (listener):**
- Variables: `EnemiesAlive` (int), plus dispatcher `OnAllEnemiesDead` (to notify the HUD).
```
Event BeginPlay
   ─► ForLoop (0 → 2)
        ─► Spawn AI From Class (BP_Enemy, location)  ─► Return Value ─► Cast To BP_Enemy
              success ─► Bind Event to OnEnemyDied ─► Add Custom Event "HandleEnemyDied"
                      ─► EnemiesAlive = EnemiesAlive + 1

Custom Event HandleEnemyDied
   ─► EnemiesAlive = EnemiesAlive − 1
   ─► Branch (EnemiesAlive == 0) ─► True ─► Call OnAllEnemiesDead
```

**Step 3 — Widget/HUD (listener of the GameMode's dispatcher):**

*3a. Build the widget* (`WBP_HUD` → Designer): add a **Text Block**, rename it `WinText`, set its text to "YOU WIN", tick **Is Variable**, and set **Visibility → Hidden**. (See F9 for creating the widget.)

*3b. Create it and bind (BeginPlay of `BP_ThirdPersonCharacter` or the Player Controller):*
```
Event BeginPlay
  ─► Create Widget (Class = WBP_HUD) ─► Return Value ─► Promote to Variable "HUDRef"
  ─► Add to Viewport (Target = HUDRef)
  ─► Get Game Mode ─► Cast To BP_GameMode
        │ Cast Succeeded
        ▼
     As BP Game Mode ─► Bind Event to OnAllEnemiesDead
                           Event (red pin) ─► drag out ─► Add Custom Event "HandleAllEnemiesDead"
```

*3c. The handler does the visibility toggle (the visibility node goes HERE, not in the BeginPlay chain):*
```
Custom Event: HandleAllEnemiesDead
  HUDRef ─► Win Text ─► Set Visibility (Visible)
```
To get the `Win Text` node from outside the widget, expose it as a function in the widget instead (cleaner):
```
In WBP_HUD:  Function ShowWin  ─►  WinText ─► Set Visibility (Visible)
In handler:  HUDRef ─► ShowWin
```

You've used: **Spawn AI**, **Casting**, **Dispatcher (twice)**, **Widgets**, **Damage**.

---

## B9. Common communication errors

| Error / symptom | Meaning | Fix |
|---|---|---|
| `Accessed None trying to read property X` | The reference variable is empty | Set it (Instance Editable in level, BeginPlay, or from overlap); check with **Is Valid** |
| Cast always fails | Wrong class / object isn't that type | Print the object's name (`Get Display Name`), check parent classes |
| Interface message does nothing | Target doesn't implement it, or you forgot to implement the *event* | Class Settings → Implemented Interfaces; add the Event Interact node |
| Dispatcher never reaches listener | Not bound, bound to wrong instance, or bound after the call | Bind in BeginPlay, check the reference is the correct actor |
| Interface event node is missing | Interface function has outputs | It's under **My Blueprint → Interfaces** (double-click to implement as a function) |
| Can't see the variable in the level | Not Instance Editable | Tick **Instance Editable** (open eye) |
| Spawned actor's reference is empty at Begin Play | Timing | Use **Expose on Spawn**, or use the `Return Value` of Spawn Actor directly |

---

# PART C — OTHER THINGS THAT CAN APPEAR ("y demás cosas vistas en clase")

Quick refresher; build a tiny example of each if you have time.

### C1. Blueprint basics
- **Variable types:** Boolean, Integer, Float, String, Name, Text, Vector, Rotator, Transform, Object Reference, Class Reference, **Array**, **Map**, **Set**, **Struct**, **Enum**.
- **Function vs Macro vs Custom Event:**
  - **Function:** reusable, can return values, **no latent nodes** (Delay).
  - **Macro:** inlined, can have multiple exec outputs and latent nodes.
  - **Custom Event:** callable from anywhere in the graph, supports latent nodes, can be bound to dispatchers.
- **Flow control:** `Branch`, `Sequence`, `ForLoop`, `ForEachLoop`, `WhileLoop`, `Switch`, `DoOnce`, `DoN`, `FlipFlop`, `Gate`, `Delay`, `Retriggerable Delay`.
- **Event Tick** = every frame (`Delta Seconds`). Prefer **Timers** (`Set Timer by Event/Function Name`) for periodic things.
- **Construction Script** = runs when the actor is placed/changed in the editor (good for procedural layout).

### C2. Collisions and triggers
- **Overlap** (Begin/End) = "passes through" → events on components.
- **Hit** = blocking collision.
- **Collision Presets**: `BlockAll`, `OverlapAll`, `OverlapOnlyPawn`, `NoCollision`, etc. Check **Generate Overlap Events**.
- **Trigger Box / Trigger Volume** → in Level BP or as components.
- **Line Trace By Channel / Sphere Trace** — detect what's in front (shooting, interaction). Output: **Hit Result** → `Break Hit Result`.

### C3. Spawning & destroying
- `Spawn Actor From Class` (Transform, Collision Handling Override, Owner).
- `Destroy Actor`; `Set Life Span` (auto-destroy).
- **Expose on Spawn** variables for initialization.

### C4. Input (Enhanced Input in UE5)
1. Create **Input Action** (`IA_Move`, `IA_Jump`, `IA_Interact`).
2. Create **Input Mapping Context** (`IMC_Default`) mapping keys → actions.
3. In the player's BeginPlay: `Get Player Controller → Get Enhanced Input Local Player Subsystem → Add Mapping Context`.
4. In graph: event `IA_Move` (Triggered) → Add Movement Input.
*(Older projects use Project Settings → Input → Action/Axis Mappings.)*

### C5. UI (UMG Widgets)
- Create **Widget Blueprint** (`WBP_HUD`): Designer (visual) + Graph (logic).
- Show it: `Create Widget` → `Add to Viewport`. Hide: `Remove from Parent`.
- Bind a text/progress bar: Details → **Bind** (or update via a function/dispatcher).
- Input mode: `Set Input Mode UI Only / Game Only`, `Set Show Mouse Cursor`.
- **Button → On Clicked** event.

### C6. Animation
- **Animation Blueprint**: Event Graph (gets data: speed, IsFalling) + **Anim Graph** (State Machine: Idle/Walk/Run/Jump).
- **Blend Space** (speed → blends idle/walk/run).
- **Anim Montage** (attack animations) → `Play Anim Montage` (uses Slot).
- **Anim Notify** (fire an event at a moment in the animation, like a hit frame).

### C7. Other useful things
- **Materials**: `Create Dynamic Material Instance` → `Set Scalar/Vector Parameter` (change color/glow at runtime).
- **Sounds/Particles**: `Play Sound at Location / Spawn Sound Attached`, `Spawn Emitter / Niagara System at Location`.
- **Level management**: `Open Level (by Name)`, `Get Current Level Name`.
- **Data**: **Data Table** + Struct for item stats, **Save Game** object for saving.
- **Damage system**: `Apply Damage` / `Apply Radial Damage` → `Event AnyDamage` / `Event PointDamage` in receiver.
- **Timers**: `Set Timer by Event` (Time, Looping) / `Clear and Invalidate Timer`.
- **Child Blueprints / Inheritance**: make `BP_EnemyBase` and children (`BP_Zombie`, `BP_Robot`) overriding values/functions.

---

# PART D — PRACTICE EXAM (do these in order, ~2–3 h total)

Create a new level with a floor, some walls, and the Third Person template character.

### Exercise 1 — Patrolling enemy (AI) ⏱ 20 min
1. `BP_Enemy` (Character). Class Defaults → Auto Possess AI = Placed in World or Spawned.
2. Nav Mesh Bounds Volume covering the floor, check with **P**.
3. Place 3 Target Points; give the enemy a `PatrolPoints` array (Instance Editable) and fill it in the level.
4. Implement the patrol loop with `AI MoveTo` + `% Length` + `Delay` (see A5).
✅ *Check:* enemy loops forever between points, turning towards where it walks.

### Exercise 2 — Chase the player ⏱ 20 min
1. Add `DetectionSphere` (radius 700) to `BP_Enemy`.
2. Begin Overlap → Cast to player → `AI MoveTo (Target Actor = player)`. Set `Max Walk Speed` higher.
3. End Overlap → `Stop Movement` → resume patrol.
✅ *Check:* enemy leaves its route to chase, then returns. (Fix double-movement conflicts with a bool `IsChasing`.)

### Exercise 3 — Button & Door (Event Dispatcher) ⏱ 20 min
1. `BP_Button` with a trigger box and the dispatcher `OnButtonPressed`.
2. `BP_Door` with `LinkedButton` (Instance Editable) and a Timeline to slide.
3. Bind in BeginPlay; call in overlap.
4. Extra: make **two doors** listen to the same button (shows the one-to-many point).
✅ *Check:* both doors open when you step on the button.

### Exercise 4 — Interact Interface ⏱ 25 min
1. `BPI_Interactable` with `Interact(Interactor : Actor)`.
2. Implement in `BP_Door` (toggle), `BP_Lamp` (toggle light), `BP_Chest` (Print "Gold!").
3. Player: key E → line trace forward → `Interact (Message)` on Hit Actor.
✅ *Check:* E works on all three **without any Cast** in the player.

### Exercise 5 — Enemy dies → counter & win message ⏱ 40 min
Follow **B8**. Add: player shoots/click → line trace → `Apply Damage` on enemy.
✅ *Check:* after killing all enemies, a "YOU WIN" text appears.

### Exercise 6 (bonus) — Behavior Tree version of 1+2 ⏱ 40 min
Redo exercises 1+2 with a Blackboard, Behavior Tree, AI Perception (A6 method 2 + A7).

---

# PART E — Night-before checklist ✅

**Be able to do from memory (without looking):**
- [ ] Create an AI-controlled Character (Auto Possess AI, AI Controller Class)
- [ ] Place and verify a NavMesh (P key)
- [ ] `AI MoveTo` to an actor and to a location; handle On Success / On Fail
- [ ] Random wander (`Get Random Reachable Point in Radius`)
- [ ] Patrol with an array of Target Points + index loop
- [ ] Chase with a sphere overlap **and** know what AI Perception is
- [ ] Explain Blackboard / Behavior Tree / Selector / Sequence / Task / Decorator / Service
- [ ] Create a **Blueprint Interface**, implement it in 2+ classes, call it with the Message node
- [ ] Create an **Event Dispatcher**, Call it, Bind it (and why you need a reference)
- [ ] Explain **Cast** and when NOT to use it (Tick, many classes)
- [ ] Explain the difference: Interface vs Dispatcher vs Cast
- [ ] Fix `Accessed None`
- [ ] Spawn an actor/AI at runtime
- [ ] Timeline + Lerp for moving an object
- [ ] Create a Widget and show it; update it from gameplay
- [ ] Enhanced Input basics (Input Action, Mapping Context)

**Tomorrow before the exam:**
- Sleep. Seriously.
- Have the project open, **engine compiled/shaders ready** (open the editor early so it doesn't take a long time).
- Know where your exam deliverable must be saved/submitted.
- Save + package/zip as the teacher asks.

---

# PART F — My study-session Q&A (questions I asked while building)

## F1. What parent class should `BP_Door` be?
**Actor.** Anything placed in the level that just sits there and reacts (door, button, lamp, chest, coin) is an **Actor**. Use **Character** only for things that need movement + AI (enemies, player).
- Add components: **Static Mesh** (door), **Box Collision** (trigger).

## F2. Is there a Lerp node for locations in the Timeline? How do I get ClosedLocation / OpenLocation?
Yes: right-click → **Lerp** (wildcard; becomes **Lerp (Vector)** when you plug Vectors in).

```
DoorTL (Float track 0→1)
  Update ─► Lerp (A = ClosedLocation, B = OpenLocation, Alpha = Track value)
        ─► Set Relative Location (target: Door Mesh)
```
Create variables: `ClosedLocation` (Vector), `OpenLocation` (Vector), `OpenOffset` (Vector, Instance Editable, e.g. `(0,0,250)`).
```
Event BeginPlay
  Door Mesh ─► Get Relative Transform ─► Break Transform ─► Location ─► Set ClosedLocation
  ClosedLocation + OpenOffset ─► Set OpenLocation
```
- `OpenDoor` → `DoorTL → Play`; `CloseDoor` → `DoorTL → Reverse`.
- Use **Relative** location so it works wherever the door is placed/rotated.

## F3. There is no "Get Relative Location" — only "Get Relative Transform"?
Depending on version, yes. Use **Get Relative Transform → Break Transform → Location** (or right-click the Transform pin → **Split Struct Pin**). For setting: **Set Relative Location**, or **Set Relative Transform** with Location only split.

## F4. I want OpenLocation to be *calculated*. And should I add a pivot for a hinge door and rotate it?
**Calculated open location:** `OpenLocation = ClosedLocation + (Direction × Distance)`.
- Fixed: use `OpenOffset`.
- Size-based: **Get Component Bounds → Box Extent → Z × 2** = door height → `Make Vector(0,0,height)`.

**Hinge door: yes, use a pivot.**
1. Add a **Scene** component `Pivot`.
2. Make the **Door Mesh a child of Pivot**.
3. Put `Pivot` at the hinge edge; offset the mesh so its edge touches the pivot origin (e.g. mesh relative Y = 50 for a 100-wide door).
4. Rotate the **Pivot**, not the mesh:
```
Variable OpenAngle (float, Instance Editable, default 90)
DoorTL Update ─► Track value × OpenAngle ─► Make Rotator (Yaw) ─► Set Relative Rotation (Pivot)
```
Swings the wrong way → make `OpenAngle` negative.

## F5. How do I trigger the door events?
`OpenDoor` and `CloseDoor` must be **Custom Events** in the Event Graph (they drive a Timeline, so not Functions).
- **A. Trigger volume:** Box Collision `Trigger` in `BP_Door` → Begin Overlap → Cast to player → `OpenDoor`; End Overlap → Cast → `CloseDoor`.
- **B. Button:** Event Dispatcher `OnButtonPressed` (Call in button, Bind in door with an Instance Editable `LinkedButton` reference) → `OpenDoor`.
- **C. Press E:** implement `BPI_Interactable` in the door → Event Interact → **FlipFlop** (A: OpenDoor, B: CloseDoor); player sends Interact (Message).

## F6. How do I add an Input Action to the default ThirdPersonCharacter (Enhanced Input)?
1. Content Browser → `Content/ThirdPerson/Input/Actions` → right-click → **Input → Input Action** → `IA_Interact` (Value Type **Digital (bool)**).
2. Open `IMC_Default` → Mappings **+** → choose `IA_Interact` → set key **E**.
3. In `BP_ThirdPersonCharacter` Event Graph → add the **IA_Interact** event → use **Started** (once per press):
```
IA_Interact (Started)
  ─► Line Trace By Channel (Start = camera location, End = Start + camera forward × 300)
  ─► Break Hit Result ─► Hit Actor ─► Interact (Message)
```
The template already adds `IMC_Default` in BeginPlay, so you don't need to do that.

## F7. "Triggered" fires multiple times per press — or is the character blocking the trace?
Both can happen:
1. **Triggered fires every frame while the key is held** (even a quick tap = several frames) → a FlipFlop opens/closes repeatedly. **Use `Started`** (once per press).
2. **The trace can hit your own character.** Add **Self** to **Actors to Ignore** (or tick Ignore Self), start from the camera and use the **camera's** forward vector.
3. **Debug:** Line Trace → **Draw Debug Type = For Duration**; `Print String` ← **Hit Actor → Get Display Name**.

## F8. I created my own `BP_GameMode` — do I need to set it in Project Settings?
**Yes, you have to tell Unreal to use it** (creating it isn't enough). Two ways:

**Option 1 — Whole project:** *Edit → Project Settings → Maps & Modes → Default Modes → **Default GameMode** → `BP_GameMode`.*

**Option 2 — Only this level:** *Window → **World Settings** → **GameMode Override** → `BP_GameMode`.* (World Settings override beats Project Settings.)

Then **open `BP_GameMode` → Class Defaults** and set what it spawns/uses:
- **Default Pawn Class** → `BP_ThirdPersonCharacter` (otherwise you spawn as the wrong/default pawn or nothing).
- **Player Controller Class**, **HUD Class**, **Game State Class** — only if you use custom ones.

Tip: the Third Person template ships with `BP_ThirdPersonGameMode`; you can open that one, or create `BP_GameMode` as a **child of it** so the pawn/controller are already set.

**Test it:** in the player's BeginPlay → `Get Game Mode` → **Cast To BP_GameMode** → if the cast succeeds, `Print String "GameMode OK"`. If it fails, the level is still using another game mode (check World Settings first).

## F9. I don't have `WBP_HUD` — how do I create it?
It isn't in the template; create it yourself (a Widget Blueprint = UI asset).
1. Content Browser → right-click → **User Interface → Widget Blueprint** → parent class **User Widget** → name it `WBP_HUD`.
2. **Designer tab:** drag a **Text Block** from the Palette onto the Canvas Panel → rename it (`ScoreText`) → tick **Is Variable**. For "YOU WIN" text set **Visibility → Hidden** at the start.
3. **Show it** (player or Player Controller BeginPlay):
```
Event BeginPlay ─► Create Widget (WBP_HUD) ─► Add to Viewport ─► Promote to variable HUDRef
```
4. **Update it:** in `WBP_HUD` create `SetScore (int)` → `ScoreText → Set Text`; call `HUDRef → SetScore` from the player (or bind a Dispatcher). Win message: `WinText → Set Visibility (Visible)`.
- Nothing on screen? Check `Add to Viewport` is connected, the text isn't Hidden, and your game mode uses your player.

---

# Glossary (EN ↔ ES)

| English | Español (term) |
|---|---|
| Event Dispatcher | Despachador de eventos |
| Blueprint Interface | Interfaz de Blueprint |
| Cast | Conversión de tipo / "castear" |
| Reference | Referencia |
| Possess | Poseer (controlar un pawn) |
| NavMesh | Malla de navegación |
| Behavior Tree / Blackboard | Árbol de comportamiento / Pizarra |
| Acceptance Radius | Radio de aceptación |
| Latent node | Nodo latente (tarda en terminar) |
| Overlap | Solapamiento |
| Instance Editable | Editable en la instancia (visible en el nivel) |
| Spawn | Generar / instanciar |
| Timeline | Línea de tiempo |

Good luck! 🍀
