# AvO Adventure Mk2 - Design Document

AvO is an Action RPG where each adventure is a short story in an anthology. Players are given options to finish each adventure in any way they want, from skilfully fighting enemies to cleverly solving puzzles.

Functionally, AvO has the following modes:
- **Action:** a top-down action RPG, reminiscent of Zelda: A Link to the Past. Pixel art.
- **CYOA:** Choose-Your-Own-Adventure, or interactive visual novel. 
- **System:** it's the title screen, save/load menu, and options screen.

## Development Plan

### General Systems

- `AvOAdventure`: the core engine that decides what to run. Keeps track of the actual state of the game - i.e. all the Actors, etc.
  - is initialised with a `Story`: the scenario-specific code, logic, etc
  - has `ActionModule`: the module that runs all the action scenes and handles user input during the action mode. Heavy use of `<canvas>`
  - has `CYOAModule`: the module that runs all the Choose-Your-Own-Adventure scenes. Runs a basic HTML document with `<buttons>`, etc
  - has `SystemsModule`: the module that handles the title screen, saving, loading, etc.

Run cycle notes:

- `AvOAdventure` controls the run cycle (i.e. identifying when the next frame should trigger), and has `play()` and `paint()`, which tells the appropriate modules to run their respective logic and visual update cycles.

### Specific Components

- `StoryElement`s: a general object in the game. Just an abstract class.
  - has...
    - state
    - `play()` (which calls the ActionScript, and possible handles AI) and `paint()` (which basically just calls the Animation Script)
    - Animation Script(s), ActionScript(s), ReactionScript(s)
    - physics data: solidity, x-y coordinates, size, shape. (Possibly velocity and mass, and 'exiled/carried' status, e.g. if an Item is stored in an Actor's inventory.)
  - `Actor`s: a person, whether the player character or an NPC.
    - has HP, SP, a bunch of other stats, as well as `Action` and `Intent`
    - Also has sub-flavours:
    - `Prop`s: inanimate environmental objects. Basically ignores the AI coding.
    - `Item`s: inanimate objects that can be carried in the inventory.
  - `Particle`s: things that apply Effects on anything that touches them. Comes in two flavours:
    - `Zone`s: which are temporary or permanent areas. e.g. a patch of fire.
    - `Projectile`s: lightning bolts, arrows, throwing knives, etc.
- `Asset`s: media assets.
  - Currently, only `ImageAsset`s like sprite art are considered. 
- `Action`s: actions that an Actor is taking. Usually creates a Zone that applies an Effect. (e.g. the "Punching" Action creates a small Zone in front of the Actor, and that Zone applies the "Damage" effect to anyone unfortunate enough to be in the range of the fists.)
- `Effect`s: things that are applied to Actors, e.g. "on fire for 10s" or "frozen indefinitely" (Not to be confused for VFX.)
  - has: intensity/power, duration, source. How an Actor reacts to an Effect is determined by their ReactionScript.
- `VFX`s: visual effects, attached to Actors (e.g. poison bubbles to indicate an Actor is poisoned) or to the screen itself (e.g. a cut-in for an All-Out-Attack ala Persona 4.) (Only matters to ActionModule?)
- `AnimationScript`s: controls how is being painted on screen. (Only matters to ActionModule)
- `ActionScript`s: sets the rules for what an Actor is doing. (Only matters to ActionModule)
- `ReactionScript`s: controls how an Actor reacts to Effects. (Only matters to ActionModule)

Not yet decided: HUD elements for ActionModule. So what's that going to be made of?

### Misc Notes

- Before an Actor can take an `Action` (e.g. Walk West, Attack East), they must first have an `Intent` (if player character, determined by key ).
- Whether an Intent can be translated into an Action determines on the Actor's current `.state` (e.g. if "paralysed", then Actor can't move.)

### Animation

TODO

Things to discuss:
- painting the sprite for an Actor.
- animation layers.