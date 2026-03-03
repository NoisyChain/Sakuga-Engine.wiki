if you want to create your first game with Sakuga Engine and don't know what to do next, this is the perfect place to start!
* [Project setup](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character-%E2%80%90Sakuga-Engine-Wiki%E2%80%90/#project-setup)
* [SakugaActors](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character-%E2%80%90Sakuga-Engine-Wiki%E2%80%90/#sakugaactors)
* [Components](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character-%E2%80%90Sakuga-Engine-Wiki%E2%80%90/#components)
* [DataContainer and FighterProfile](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character-%E2%80%90Sakuga-Engine-Wiki%E2%80%90/#datacontainer-and-fighterprofile)
* [States, Stances and Moves](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character-%E2%80%90Sakuga-Engine-Wiki%E2%80%90/#states-stances-and-moves)
* [Graphics and Animations](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character-%E2%80%90Sakuga-Engine-Wiki%E2%80%90/#graphics-and-animations)
* [Hitboxes](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character-%E2%80%90Sakuga-Engine-Wiki%E2%80%90/#hitboxes)
* [Extra Variables](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character-%E2%80%90Sakuga-Engine-Wiki%E2%80%90/#extra-variables)
* Color Palettes (coming soon)
* Intros and Outros (coming soon)
# Project setup
After you successfully donloaded or copied the repository, it's time to open it as any other Godot project.

[insert engine screnshot here]

To start your character, you have 2 options. You can:
* Create everything from scratch
* ...or clone one of the template characters and use it as a base for your character.

The template characters are located in the Fighters folder, but for this guide, we're gonna start with a blank character.

**(!NOTE):** It's good for organization to create a separate folder for everything in your project, including fighters and their related assets.

# SakugaActors
Every controlable node in Sakuga Engine inherits from the SakugaActor node. The current supported SakugaActors are:
* **SakugaFighter:** the character you control to fight
* **SakugaSpawnable:** generic class for every actor your fighter can spawn, like projectiles and similar elements

To create a SakugaFighter, first you need to create a new Scene.

[create a scene screenshot]

In this empty scene you create a new SakugaFighter node

[create a SakugaFighter node screenshot]

Now we can start adding components to this empty Fighter.

# Components
Components are fundamental pieces for the SakugaActor. The main SakugaActor uses the components to control important behaviors.

For components we have:
* **PhysicsBody:** the physics component, used for movement, collisions and hitboxes/hit detection
* **InputManager:** used to store into and read the input buffer
* **FighterVariables:** tracks the base parameters like health, super gauge and damage scaling, with the possibility to add ExtraVariables to it for custim behavior conditions
* **FighterStateMachine:** the main state manager, used to read stances to control moves and transitions to other states
* **FrameAnimator:** works with the StateMachine to read states and animations
* **CombatTracker:** used to track match parameters like damage, combos and frame advantage
* **SoundQueue:** a special sound manager to make sound playing rolback-safe. Use this if you want your fighter to play sounds
* **AIBrain (only for SakugaFighter):** the CPU behavior tree manager, used for CPU matches
* **FrameTimer:** a special timer class that counts with frames instead of seconds. You need to define a bunch of these FrameTimes for your character

To create the components you can simply search for them in the Create new node window. Create all the nodes listed above to have a functional character.

# DataContainer and FighterProfile
SakugaActors are not made of only nodes, everything that defines data is a Resource. The central Resource for your Actor is a **DataContainer**.

[DataContainer screenshot]

In the DataContainer you define everything your Actor can reference (like States, Stances and Hitboxes), and define parameters like health and super gauge.

Another important Resource for your SakugaFighter is a **FighterProfile**. This is only important for Fighters since it defines surface-level infor about your character like name and visual assets for menus and HUD.

[FighterProfile screenshot]

To create a DataContainer and a FighterProfile for your Fighter, just create new resources.

[Create a DataContainer and a FighterProfile screenshot]

# States, Stances and Moves
We can say these are the 3 most important resource types for a SakugaActor. If you were wondering why the components have little to no parameters at all, it's because all the meat of a SakugaActor is stored in these 3 resources.

### FighterState
A *FighterState* is what defines the Actor's behavior directly. Your Fighter will have a lot of them, no matter how simple your game will be.

[FighterState screenshot]

A FighterState contains a bunch of parameters, we can divide them into two categories: **Properties** and **Events**.

Properties are the state's base values:
* **StateName:** the state's name. Only for debugging purposes
* **BaseStance:** an extra parameter to define if the character is neutral, crouching or airborne
* **Type:** the state's type. States can be of type Null, Movement, Combat, Blocking, Hit Reaction or Locked. Definging the correct state type is important for the state to choose the correct behavior in the components.
* **Duration:** the state's length
* **Loop/LoopFrames:** states can loop through the range defined in LoopFrames. If Loop is turned off the state will stop at the last frame
* **TurnState:** if this value is set to anything bigger than -1, the state index referenced by this value will play at a side change
* **HitStinFrameLimit:** if this value is set to anything bigger than -1, the state will freeze during a hitstun, allowing for a variable hitstun state length. This is done like this to acomodate hitstun decay.
* **AIFlags:** flags used by the AIBrain component to decide which action to use based on the opponent state's flags.

Events are the state commands for the Actor:
* **StateProperties:** 
* **StatePhysics:** 
* **HitboxStates:** 
* **AnimationEvents:** 
* **StateProperties:** 
* **ThrowPivot:** 
* **StateTransitions:** 
* **AnimationSettings:** 

### FighterStance

### MoveSettings

# Graphics and Animations
# Hitboxes
# Extra Variables
