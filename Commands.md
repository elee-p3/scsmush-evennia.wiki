This page documents any custom commands that have been added to SCSMUSH differing from what's offered in the evennia repo. This includes both new commands that have been added and native evennia commands that have been modified. Commands are documented by their class name in _bboards.py_, _chargen_commands.py_, _command.py_, or _combat_commands.py_ and further defined by a properties table that lists some key information. 

Command properties are defined as follows:

| Property | Description                                                                        |
|----------|------------------------------------------------------------------------------------|
| Name     | The primary key used to invoke the command in-game.                                |
| Type     | Indicates if the command is original to the SCSMUSH repo or modified from Evennia. |
| Aliases  | Alternate options to invoke the command in-game.                                   |

# Social commands

## CmdFinger

This command is used to display a player character's profile information.

| Property | Description                             |
|----------|-----------------------------------------|
| Name     | +finger                                 |
| Type     | Original                                |
| Aliases  | finger, oocfinger, +oocfinger           |

### Usage

**Input**

`+finger Ivo`

**Output**

```
Paste an example here.
```

# Combat commands

WIP

# System commands

WIP