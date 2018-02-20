[ Work in Progress ]

_Topic: My thoughts on what a reasonable project architecture might look like, based on my own successes and failures in the industry. This is oriented towards a typical game with a potentially long-lived codebase._

# Core Architecture

_A typical project has a non-linear productivity curve. At first you work very fast. Then productivity slows as the rigidity of your system begins to actively resist change. Planning and strategy can combat this if employed early. I strive here for maximum composability, at the cost of increased complication in initial code._

_Unity is built for a compositional code setup. There are some strong perks for playing along with it, i.e. hot-reloading of code, easier serialization, and increased flexibility of individual scripts. Interface inheritance is a useful trait we can borrow from OOP, itself becoming a high-speed mechanism for checking whether a script supports certain kinds of messages. More nuanced features of C# should be avoided, especially when they result in code that is CPU and memory inefficient. If you are ever curious about the efficiency of the code that Unity is compiling, try inspecting the assemblies with [IL Spy](https://github.com/icsharpcode/ILSpy), and see how many IL instructions are being generated from your source code._

## Data Types

_Emphasis is placed on separation-of-concerns and mitigating the lost productivity of merge conflicts. Code and assets are split into many locations where they can be worked on separately without disrupting others. This might seem low-velocity at first, but the benefits are medium/long-term._

### Scene/Map
The level geometry, which includes lighting, occlusion data, triggers, Entities, etc.

### Pawns
Objects that can perform actions. E.g. enemies, player avatars, doors, props.

Their scripts include functions to add instructions, I.e. MoveToLocation(), Jump(), TakeDamage(), etc. Pawns on their own do not contain controlling logic (see Controllers). Think of them as brainless bodies that can be possessed but would otherwise do nothing. It is helpful to program these to interfaces, so they can be controlled in high-level ways:

```c#
public interface IDamageable
{
    event Action OnDeath { get; set; }
    bool IsDead();
    void TakeDamage( int damage );
}

public interface ICombatant
{
    void Attack( IDamageable target );
    void SetGoalPosition( Vector3 worldPosition ); 
}

public class BasicEnemyPawn : MonoBehaviour, ICombatant, IDamageable
{
    public Health = 10;
    
    public void TakeDamage( int damage )
    {
        this.Health -= damage;

        if ( this.IsDead()  && ( this.OnDeath != null ) )
        {
            this.OnDeath();
        }
    }

    public event Action OnDeath { get; set; }

    public bool IsDead()
    {
        return this.Health <= 0;
    }

    //...
}
```

### Controllers
Scripts that issue commands to Pawns. Examples make the use clear:
1. **PlayerController**: Listens for user input and issues commands to the PlayerPawn.
2. **CameraController**: Commands the MainCamera to pan towards the PlayerPawn.
3. **ReplayController**: Plays back user input on a given Pawn.

This architecture decouples the game logic and the entities within the world, making it easier to change their functionality.

```c#
public class BasicEnemyController : MonoBehaviour
{
    [ SerializeField ]
    private BasicEnemyPawn _pawn;

    [ Inject ]
    private PlayerPawn _playerPawn;
    
    private void OnEnable()
    {
        this._pawn.OnDeath += OnDeathHandler;
        this._pawn.SetGoalPosition( _playerPawn.transform.position );
    }

    private void OnDisable()
    {
        this._pawn.OnDeath -= OnDeathHandler;
    }

    private void OnDeathHandler()
    {
        Debug.Log( "AH I DIE" );
    }
}
```

### Entity
A grouping of a Pawn and a Controller. Typically in a prefab for easy loading. An Entity should be capable of being dropped into a world and function without error.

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

[Github](https://github.com/modesttree/Zenject) [Asset Store](https://assetstore.unity.com/packages/tools/zenject-dependency-injection-ioc-17758)

Zenject is a framework through which you can implement the strategies discussed above. The tool provides a mechanism for (E.g.):
* Game Modes to summon the assets they need to operate.
* Controllers to find assets within the scene that they require to function. For example, a CameraController can find the PlayerPawn and Camera it is meant to track and puppet.
* Managing Contexts so that your game can function in a variety of ways without having to change controllers or game modes. This facilitates Unit Testing. E.g., running your level in a mock context that features no player, to make sure the enemies still function as intended.
* Advanced memory and object lifetime management via Memory Pools, Factories, Singletons, and more.

In Zenject, you author Installers which define dependencies in your game. Contexts then load these dependencies in intelligent ways. If another script needs a dependency, it simply uses the `[Inject]` tag, and the dependency is linked at runtime.

Zenject inverts dependencies by making resources available for use by all in a controlled way, as opposed to a typical singleton setup which makes the caller responsible for finding the objects they need.

It is worth noting that DI is not a use case in itself, it is a mechanism through which you implement a code architecture that suits your needs.

Example:

```c#
public class PlayerController : ITickable
{
    // This is automatically made available to your controller via the Zenject Context.
    [ Inject ]
    PlayerPawn _playerPawn;

    public void Tick()
    {
        if ( Input.GetButton( "Jump" ) )
        {
            this._playerPawn.Jump();
        }
    }
}
```

## UnityRx: Message Bus

UnityRx allows you to inject signal buses into objects. A signal bus is a channel through which to share event data between objects. This inverts control by allowing objects to talk via signals instead of directly to each other.

[Github](https://github.com/neuecc/UniRx) [Asset Store](https://assetstore.unity.com/packages/tools/unirx-reactive-extensions-for-unity-17276)

# High Quality Code
_Code needs to be robust and optimal if your project is to be stable._

The following traits are desirable in a high-quality codebase:
1. Function side-effects are as low as possible.
2. Errors in the input and calculations are accounted for. References are null checked, division-by-zero is accounted for, etc.
3. Runtime memory allocation is kept to the bare minimum. Cache data whenever possible. C#'s standard library is an allocation monster, so always check the documentation to ensure you understand the side effects of using standard functions.
4. Each frame is doing the bare minimum amount of work required. Use the most efficient algorithm for the task. You will be thankful later on when you have spare frame time for additional features.

Less important but still impactful:
1. Code is enclosed in appropriate namespaces.
2. Code style is consistent across all source files.
3. All code is reviewed by one or more engineers. High quality code is a group effort.
4. Create a build every night and smoke test it every morning. A build server is helpful here.
