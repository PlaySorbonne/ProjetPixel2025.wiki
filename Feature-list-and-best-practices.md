# Tower defense gameplay
## Player Controls
### Mouse
- Mouse3dInteraction: must always be unique and present in level. Can return when a player clicks on a 3D object in the world.
- PlayerCamera: [...]

## Player gameplay objects:
### Spaceship elements:
- Spaceship: main spaceship object. Targeted by enemies. If destroyed, the player loses.
- Shield: element of spaceship. Acts as additional healthbar for the ship.
### Others:
- TowerBase: default tower class. Automatically shoots enemies when in range. Powers down when ship is destroyed.

## Waves & Enemies
- WaveManager: must always be unique and present in level. Trigger each wave of enemies, applies difficulty curve changes, is notified when all enemies of a wave are defeated.
- EnemySpawner: spawn point of enemies. Enemies spawn in a square (size can be defined).

## Transversal components
- DamageableObject: used as component, commonly stored in the "damageable" variable of an actor. Handles the health of an actor, and all damage calculations done when this actor is attacked.


# Strategic Layer
nothing here yet

# Debug tools

## Console 

- Commands are registered in a CommandRegistry, with `registry.register_command`, with a name, and a command object
- You can either create a `Command` object directly, or an object extending Command, for more complex commands

```gdscript
# simple command
registry.register_command("ping", Command.new("ping", 
	  [],
	  func(): logger.print("pong"), 
	  {"usage": "ping", "description": "Affiche \"pong\""}))

# more complex command
registry.register_command("give-tower", GiveTowerCommand.new(logger))
```
- A simple command object is created with a command name, a list of argument types, a callable which is the command execute function, and usage + description of command in a dictionary (these are displayed in the help command)
- A more complex command object can be created like this :

```gdscript
extends Command
class_name MyCustomCommand

var logger: CommandsLogger

func _init(logger: CommandsLogger) -> void:
	super("custom-command", [PositiveIntArgumentType.new()])
	self.logger = logger
	self.infos = {
		"usage": "custom-command <number>",
		"description": "Command description"
	}

func execute(arguments: Array):
       pass
```

- The logger object is used to print informations in the console, you can use logger.print("message") with an optional second parameter which is an enum value from the Logger class describing the message type, which change the color of the message in the console (info, warning, error). When using a logger in a custom command class, pass it as an argument to its constructor.
- Commands are registered in the _ready function of the console class. You can use existing commands to get a template of what to do.
- Argument types classes represent an argument and are used for parsing. An argument type class is very simple, it just has a parse function and extend the ArgumentType class.

```gdscript
extends ArgumentType
class_name PositiveIntArgumentType
	
func parse(value: String) -> int:
	var n = value.to_int()
	if n < 1:
		return -1 # -1 means error here
	return n
```
- Some argument types can also have a `get_completions` function to get all possible values (see EnumArgumentType for an example)