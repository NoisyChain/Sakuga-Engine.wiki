if you want to create your first game with Sakuga Engine and don't know what to do next, this is the perfect place to start!
* [Project setup](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character/#project-setup)
* [SakugaActors](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character/#sakugaactors)
* [Components](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character/#components)
* [DataContainer and FighterProfile](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character/#datacontainer-and-fighterprofile)
* [States, Stances and Moves](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character/#states-stances-and-moves)
* [Extra Variables](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character/#extra-variables)
* [Hitboxes](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character/#hitboxes)
* [Graphics and Animations](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character/#graphics-and-animations)
* Color Palettes (coming soon)
* Intros and Outros (coming soon)
* [Selecting your Fighter](https://github.com/NoisyChain/Sakuga-Engine/wiki/Creating-your-first-character#selecting-your-fighter)

**(! Note)** This guide assumes you already have some previous experience with Godot. This is not a Godot tutorial so don't expect to see basic engine features being explained here.

# Project setup
After you successfully donloaded or copied the repository, it's time to open it as any other Godot project.

![Godot editor](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/0_shot_editor.png)

To start your character, you have 2 options. You can:
* Create everything from scratch
* ...or clone one of the template characters and use it as a base for your character.

![Dummy character](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/1_shot_dummy.png)
![Kaede (the complete template character)](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/2_shot_kaede.png)

The template characters are located in the Fighters folder, but for this guide, we're gonna start with a blank character.

**(! Note)** It's good for organization to create a separate folder for everything in your project, including fighters and their related assets.

# SakugaActors
Every controlable node in Sakuga Engine inherits from the SakugaActor node. The current supported SakugaActors are:
* **SakugaFighter:** the character you control to fight
* **SakugaSpawnable:** generic class for every actor your fighter can spawn, like projectiles and similar elements

To create a SakugaFighter, first you need to create a new Scene. In this empty scene you create a new SakugaFighter node.

![Create a SakugaFighter node](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/3_shot_sakugafighter_create.png)
![The SakugaFighter node](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/4_shot_sakugafighter_node.png)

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

![DataContainer](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/5_shot_datacontainer.png)
![FighterProfile](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/6_shot_fighterprofile.png)

In the DataContainer you define everything your Actor can reference (like States, Stances and Hitboxes), and define parameters like health and super gauge.

Another important Resource for your SakugaFighter is a **FighterProfile**. This is only important for Fighters since it defines surface-level infor about your character like name and visual assets for menus and HUD.

To create a DataContainer and a FighterProfile for your Fighter, just create new resources.

# States, Stances and Moves
We can say these are the 3 most important resource types for a SakugaActor. If you were wondering why the components have little to no parameters at all, it's because all the meat of a SakugaActor is stored in these 3 resources.

### FighterState
A *FighterState* is what defines the Actor's behavior directly. Your Fighter will have a lot of them, no matter how simple your game will be.

![FighterState](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/7_shot_state.png)

To create a new FighterState, you can either copy an existent FighterState or create a new FighterState Resource.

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
* **StateProperties:** sets the Actor's property flags
* **StatePhysics:** defines physics behavior. You can control X or Y velocity, gravity, input influence and inertia
* **HitboxStates:** changes hitboxes based on the DataContainer's hitbox list
* **AnimationEvents:** calls various events like spawn objects, teleport or play sounds
* **ThrowPivot:** controls the opponent offset in case of a throw state
* **StateTransitions:** transitions to a new state based on set conditions
* **AnimationSettings:** controls the animation being played. You can have multiple AnimationSettings to call different animations with different parameters at any moment of the state.

### FighterStance
A *FighterStance* controls what moves can be called. It also contains some extra state settings.

![FighterStance](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/8_shot_stance.png)

To create a new FighterStance , you can either copy an existent FighterStance or create a new FighterStance Resource.

Stances are a fairly simple resource. It's purpose is to mostly be a container for moves. You can have as many stances you want with as many moves you want. The fighter will always treat the stance of index 0 as the main stance.
* **IsDamagePersistent:** with this enabled, the stance will not reset to the main stance when getting hit.
* **IsRoundPersistent:** with this enabled, the stance will not reset to the main stance after a round transition.
* **Moves:** this is your move list. Here you add the required MoveSettings resources for your stance. You can have only 1 stance with all your moves or share your moves across multiple stances and call stances dynamically.
* **HitReactions:** A lookup tabble for all the hitstun states your fighter can enter. This list is used for hit detections to access consistent hitstun states for all the fighters in your game, therefore the states being listed need to be equivalent for all your fighters.

**About Block, Recovery and Throw Escape states**

**Block states** are called automatically if your Fighter is pressing backwards (Right/Left depending on the Fighter's current side) and htey detect contact with a **hitbox** or a **priximity block box**. You define the starting block state and the next states will be defined in sequence, being *enter blocking* > *blocking* > *block stun* > *exit blocking*. The states need to be in this exact order in the state list from the DataContainer.

**Recovery states** can be called if you are in a hit reaction state, but your hitstun is depleted. there are Ground Recovery states, Air Recovery states and an OTG Recovery state.

**Throw Escape states** are the ones you call to escape a throw move. You define the action and the reaction (in case the fighter in question is the opponent).

### MoveSettings
*MoveSettings* is the Resource for moves. Moves control the states you call via inputs with several parameters and conditions.

![MoveSettings part 1](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/9_shot_move.png)
![MoveSettings part 2](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/9_shot_move_2.png)

To create a new MoveSettings , you can either copy an existent MoveSettings or create a new MoveSettings Resource.

Every action for your character that requires an input, from walking to your super moves, needs to have a MoveSettings resource.

At first glance a move can be a bit overwhelming, but all the parameters assure total control of your character's functionality.

**Move Parameters**
* **MoveName:** for debug purposes.
* **MoveState:** the state in the DataContainer's state list the move will call if successfully executed.
* **SkipCheck:** if this toggle is on, the state machine will ignore this move unless it's being called by another move as a cancel transition.
* **Inputs:** the input command for the move.
* **SideChange:** for debug purposes.
* **MoveEnd:** the condition to what the state will consider its end.
* **MoveEndState:** the state to which the move will transition when it ends. Leave it as -1 for the move to not transition to any state.
* **ChangeState:** this move will call a new stance if the value is a valid stance index.
* **FrameLimit:** this move will only be valid if the current state frame is lower than this value. Leave it as -1 to ignore.
* **SuperFlash:** this move will freeze the opponent at the start. Useful for super moves or other types of moves.
* **Priority:** this will override the natural "last one is first, first one is last" move order priority. Moves with higher priority will block moves with lower priority in the iternal move buffer.

**Move Conditions**
* **SuperGaugeRequired:** this move will only be executed if you have the required amount of super gauge.
* **BuildSuperGauge:** this move will add super gauge while it's running.
* **HealthThreshold:** this move will only be called if the fighter has a certain amount of health.
* **SpendHealth:** this move will cost your health. It can still be called if your health is too low, but it will not spend any more health.
* **DistanceArea:** this move will only be called at the specified distance. Useful for proximity moves.
* **MinimumHeight:** this move will only be called if the fighter is at this Y position minimum. Only for air moves.
* **IsSequenceFromStates:** you can list specific states which this move will be allowed to transition from. Every other state will lock this move.
* **IgnoreStates:** you can list specific states which this move will ignore. Every other state will be valid for this move.
* **CanCancelTo:** here you can set specific move cancels with specific conditions to allow cancels. You can set whiff cancel moves (for rekkas and auto combos) or kara cancels here.
* **ExtraVariablesRequirement:** if your character has any extra variables, you can use them as conditions here.
* **ExtraVariablesChange:** you can set values for extra variables here in case you want to lock any moves that require them.

**Move Flags**
* **CanBeOverrided:** this move can be freely overrided for a buffered move.
* **CanOverrideToSelf:** this move can be overrided to itself if the same move is buffered.
* **PriorityBuffer:** if the current running move has a bigger priority, this move will not be buffered.
* **IgnoreSamePriority:** this move will ignore any buffered moves with the same set priority.
* **InterruptCornerPushback:** if you're being pushed away from the corner after a hit confirm, this move will stop the pushback at start.
* **AcceptNullStates:** this move will treat every null state as valid.
* **AcceptCombatStates:** this move will treat every combat state as valid.
* **AcceptBlockingStates:** this move will treat every blocking state as valid.
* **AcceptHitReactionStates:** this move will treat every hit reaction state as valid.
* **IgnoreHitstop:** this move will will cut hitstop.
* **IgnoreHitstun:** this move will will cut hitstun.
* **UseOnGround:** this move is a ground move only.
* **UseOnAir:** this move is an air move only.

**(!Note 1):** Every movement state is considered valid and every locked state is considered invalid. You cannot change it.

**(!Note 2):** You can set UseOnGround and UseOnAir at the same time to make a move that can be executed on both conditions.

# Extra Variables
You can define additional variables for custom conditions and behaviors using **ExtraVariable** components.

![ExtraVariable](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/10_shot_extravariable.png)

ExtraVariables are meant to be used for extra parameters for moves or extra meters for characters. An ExtraVariable contains:
* **Value:** the variable's current value
* **Factor:** the character's current factor to increase/decrease with time
* **Mode:** defines if the value will increase or decrease with time or neither

You can define how the variable will behave with the following options:
* **MaxValue:** the maximum value the variable can reach. The minimum value is always 0.
* **StartingValue:** the value in which the variable will initialize.
* **StartingFactor:** if the variable's mode is set to INCREASE or DECREASE, factor will be added/subtracted from the vatiable's value.
* **StartingMode:** the initial mode for the variable. It can be IDLE (nothing will happen), INCREASE (the value will increase based on its factor) or DECREASE (the value will decrease based on its factor).

Also, you can change the variable's behavior based on certain conditions using the ExtraVariableBehavior resource:
* **SetValue:** defines if Value will be changed or not
* **Factor:** changes the variable's Factor
* **Value:** changes the variable's Value if allowed by SetValue
* **IsRandom:** picks a random value
* **Range:** if IsRandom is activated, the value will be defined by a number between Value and this
* **Mode:** changes the variable's Mode

# Hitboxes
*Hitboxes* are collision areas used to detect hits. They are axis-aligned bounding boxes, which means they can never rotate.

![Hitboxes demonstration](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/11_shot_hitbox_demo.png)

Boxes in fighting games are categorized in 3 types: *Pushboxes* for character collisions, *Hurtboxes* to receive damage and *Hitboxes* to cause damage.

Sakuga Engine has several types of specialized hitboxes, like *Throw boxes*, *Parry boxes* and *Deflect boxes*.

Hitboxes, like everything else, are Resources you can create. You can create a HitboxSettings resource or copy an existing one.

![HitboxSettings](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/12_shot_hitboxsettings.png)

In the HitboxSettings resource you can set the Pushbox and individual HitboxElement resources. A box is defined by its *center* and *size*. Hitboxes has several other parameters for hit interactions. It can be a lot to digest but they are all self-explanatory.

# Graphics and Animations
Now that you have a functional character, it's time to render it. If you remember the first section of this guide, the FrameAnimator will come to your mind.

![FrameAnimator](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/13_shot_frameanimator.png)

This is the component used to control animations you define on the state's AnimationSettings.

![AnimationSettings](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/14_shot_animationsettings.png)

You need to configure the AnimationSettings resources in your state correct for it to work properly:
* **AtFrame:** the starting frame the Animation will play
* **SourceAnimation:** the animation name in the AnimationPlayer
* **Speed:** the speed the animation will play
* **Inverse:** if this option is on, the animation will play backwards
* **FrameStepping:** the animation will run in a stepped frequency defined here. 0 = no frame stepping
* **LimitRange:** if this option is on, the animation will only play through the defined range
* **AnimationRange:** the range in which the animation will play if LimitRange is on
* **Offset:** the OffsetNode in FrameAnimation will be moved in local position using this value

The FrameAnimator does all the animation playing process for you, you only need to define some parameters: 
* **Players:** a list of all relevant AnimationPlayers in your fighter.
* **Prefix:** if you have a lot of animations for different AnimationPlayers with distinct prefixes for any reason, you can reference them here instead of AnimationSettings
* **OffsetNode:** if you use the Offset option in your AnimationSettings, this node will be affected

**(! Note)** Your AnimationPlayer needs to have animations for it to properly work. This guide will not teach you how to make animations since this is not relevant to the subject. If your animation is imported normally to Godot and you model uses an AnimationPlayer it should work properly. This is valid for both 2D and 3D animation.

# Selecting your Fighter
Now that you have a Fighter, you probably want to see them in action. You need to include your character in the Roster resource. The Roster is a list of all selectable characters in your project.

![Roster resource](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/15_shot_roster.png)

Each Roster element is a FighterElement resource, containing your SakugaFighter instance and its FighterProfile, so your character can be properly visible in the Character Select Screen.

If you add your Fighter properly to the Roster, they should be visible and selectable in your game for everyone.

![Character Select Screen](https://github.com/NoisyChain/Sakuga-Engine/blob/main/RepoAssets/Wiki/Images/17_shot_css.png)

***
Now you know the basics to create a functional character for SakugaEngine! If you need more information about other aspects of the engine you can consult the Suplementary Material section. If you're feeling more ambitious and you need to modify the source code for a quirky system mechanic or to add new features, go to the Modifying Sakuga Engine's code section.

Now hit the streets! Good luck and keep creating!