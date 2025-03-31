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
