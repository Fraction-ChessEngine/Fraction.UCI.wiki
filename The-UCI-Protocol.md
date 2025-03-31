This page aims to provide a basic description of the UCI Protocol and all of its commands.
This page is based on [this](https://www.wbec-ridderkerk.nl/html/UCIProtocol.html) document.

- The UCI protocol is an asymetric protocol with to sides, refered to as *ENGINE* and *GUI*.
- All communication with the Engine happens via stdin/stdout in form of text commands.
- The engine must always be able to process input from stdin, even while thinking.
- All commands are terminated with a line ending.  
  *Note: Line ending encodings vary between different os*
  | Windows  | Unix | Legacy Mac |
  |:--------:|:----:|:----------:|
  |`<CR><LF>`|`<LF>`|  `<CR>`    |

- unknown commands and tokens must be handled gracefully, i.e.: should be ignored.
- if the engine receiveces a command wich is not supposed to come, it should ignored.
- The engine should boot and wait for input from the GUI,
  the engine should wait for the `isready` or `setoption` command to set up its internal parameters.
- By default all the opening book handling is done by the GUI,
  however there is an option for the engine to use its own book.
- The GUI must send a `position` command before it sends one or more `go` commands
- The engine will always be in forced mode wich means it should never start calculating or pondering without receiving a `go` command first

# Move Format

The move format is in long algebraic notation.
A nullmove from the engine to the GUI should be send as `0000`.
Examples: `e2e4`, `e7e5`, `e1g1` *(white short castling)*, `e7e8q` *(for promotion)*

# GUI commands

These are the commands send by the GUI to the engine.

## UCI
### Synopsis

`uci`

### Description

Tell engine to use the uci.
This will be send once as a first command after program boot
To tell the engine to switch to uci mode.
After receiving the uci command the engine must identify itself with the "id" command
and sent the "option" commands to tell the GUI which engine settings the engine supports if any.
After that the engine should sent "uciok" to acknowledge the uci mode.
If no uciok is sent within a certain time period, the engine task may be killed by the GUI.

## Debug
### Synopsis

`debug on | off`

### Description

Switch debug mode on or off.
In debug mode the engine should sent additional infos to the GUI to help debugging.
The engine should not be in debug mode by default and must be able to switch any time, even while thinking.

## IsReady
### Synopsis

`isready`

### Description

This is used to sync with the engine.
When the GUI as sent commands that can take some time to complete,
this command can be used to wait for the engine to be ready again
or to ping the engine to find out if its still alive.
This command is also required once before the engine is asked to do any search
to wait for the engine to finish initializing.

## SetOption
### Synopsis

`setoption name <name> [value <value>]`

### Description

This is sent to the engine when the user wants to change the internal parameters of the engine.
Changing multiple parameters requires multiple `setoption` commands.
This command must be sent when the engine is waiting.
`<name>` should not be case sensitive and may include spaces.
`<value>` also may contain spaces.
*Note: To allow unambiguous parsing substrings "name" and "value" should be avoided in both, `<name>` and `<value>`*

## Register
### Synopsis

```
register later
register name <name> code <code>
```

### Description

This is the command to try to register an engine or to tell the engine that registration will be done later.
This command should always be sent if the engine has send `registration error` at program startup.

## UciNewGame
### Synopsis

`ucinewgame`

### Description

This is sent to the engine when the next search (started with `position` and `go`) will be from
a different game. This can be a new game the engine should play or a new game it should analyse but
also the next position from a testsuite with positions only.
If the GUI hasn't sent a `ucinewgame` before the first `position` command, the engine shouldn't
expect any further `ucinewgame` commands as the GUI is probably not supporting the `ucinewgame` command.
So the engine should not rely on this command even though all new GUIs should support it.
As the engine's reaction to `ucinewgame` can take some time the GUI should always send `isready`
after `ucinewgame` to wait for the engine to finish its operation.

## Position
### Synopsis

```
position startpos [moves <moves>]
position fen <fen> [moves <moves>]
```

### Description

Tell the engine to set its internal board to `<fen>` or startpos and play the moves `<moves>` on it.
If this position is from a different game, a `ucinewgame` command should have preceeded this one.
