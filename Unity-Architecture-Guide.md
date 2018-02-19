_Topic: Tools and approaches for a [possibly] organized and stable project._

# Core Architecture

_A typical project has a non-linear productivity curve. At first you work very fast. Then productivity slows as the rigidity of your system begins to actively resist change. Planning and strategy can combat this if employed early. I strive here for maximum composability, at the cost of increased complication in initial code._

## Data Types

_Where data lives. Emphasis is placed on mitigating the lost productivity of merge conflicts. Code and assets are split into many locations where they can be worked on separately without disrupting others._

### Scene/Map
The level geometry, which includes lighting, occlusion data, triggers, Pawn placement, etc.

### Pawns
Entities that can perform actions. E.g. enemies, player avatars, doors, props.

Their scripts include functions to add instructions, I.e. MoveToLocation(), Jump(), TakeDamage(), etc. It is helpful to program these to interfaces, so they can be controlled in high-level ways:

```c#
interface IEnemy
{
    void TakeDamage( int damage );
    void SetGoalPosition( Vector3 worldPosition ); 
}
```

### Controllers
Scripts that issue commands to Pawns. Examples make the use clear:
1. **PlayerController**: Listens for user input and issues commands to the PlayerPawn.
2. **CameraController**: Commands the MainCamera to pan towards the PlayerPawn.
3. **ReplayController**: Plays back user input on a given Pawn.

This architecture decouples the game logic and the entities within the world, making it easier to change their functionality.

### Game Mode
A script that defines the overall game flow. This script has some particular responsibilities:
  1. Activate the objects required to play this mode. E.g. tell the player model to move to a spawn point and become visible; wait for the player to die then respawn them again but lower their life count; etc.
  2. Handle transitioning to other game modes gracefully.

### Dependency Context
Scene object that loads assets that the game needs to run in. In theory, different contexts represent different kinds of dependency load-outs your game can run. Examples:
  * Single Player Context: The context that loads the single player avatar, camera, and UI into your level.
  * Oculus (VR) Single Player Context: Load the Oculus rig and visuals.
  * Vive (VR) Single Player Context: Load the SteamVR rig and visuals.
  * Dummy Context: Load a dummy, indestructible player avatar and have them do nothing in the world.

## Zenject: Dependency Injection (DI)

Zenject is a framework through which you can implement the strategies discussed above. The tool provides a mechanism for (E.g.):
* Game Modes to summon the assets they need to operate.
* Controllers to find assets within the scene that they require to function. For example, a CameraController can find the PlayerPawn and Camera it is meant to track and puppet.
* Managing Contexts so that your game can function in a variety of ways without having to change controllers or game modes. This facilitates Unit Testing. E.g., running your level in a mock context that features no player, to make sure the enemies still function as intended.
* Advanced memory and object lifetime management via Memory Pools, Factories, Singletons, and more.

[Github](https://github.com/modesttree/Zenject) [Asset Store](https://assetstore.unity.com/packages/tools/zenject-dependency-injection-ioc-17758)

