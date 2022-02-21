Once an agent has checked in to your listener page and you have a session on the target, how do you interact with it?

## Basic Command Usage
All agent commands are interpreted and executed by using this syntax on the agent session page:

[pic of command]

That means that from the agent's page, make a To-Do block (use the keyboard shortcut `/todo` and select from the list), then enter your command, then add the 🎯 emoji at the end. The agent identifies a to-do block with a target emoji in it as a command to execute on the host.

Once a command is executed, the to-do block is checked and the output is added to the page in a code block:

[pic of command executed]

If you want to rerun the same command, uncheck the box and it will run at the next check-in!

[pic of unchecked command -> running again]

**Note:** the agent only interprets a to-do block as a command if it is in the outer-most section of the page. So if your command is not running, try hitting escape until the to-do block is sitting furthest to the left on the page. If you put a to-do block as a child of another block on the page, the agent will not interpret it:

[pic of example of child block vs left-most block]

# Commands
These are all of the available commands for the agent, what they do, their usage, and some examples.

## `cd`
Usage: `cd [dir]`

Description: Changes directory without invoking the shell.

Options:

Examples:

## `download`
Usage: `download [url] [[path]]` 

Description: Downloads file from a url. If `[path]` is provided, that is where the file will be written, if it can be. If `[path]` is not provided, the final component of the URI will be used as the filename.

Options:

Examples:

## `elevate`
Usage: `elevate [method] [[params]]`

Description: Attempt to elevate permissions using the designated `method`. Available methods depend on platform.

Options:

Examples:

## `getprivs`
Usage:

Description:

Options:

Examples:

## `inject` (Windows Only)
Usage: `inject [url] [pid]`

Description: Injects shellcode into the given PID using process injection (CreateRemoteThread).

Options:

Examples:

## `persist`
Usage:

Description:

Options:

Examples:

## `portscan`
Usage:

Description:

Options:

Examples:

## `ps`
Usage: `ps`

Description: Lists processes

Options:

Examples:

## `pwd`
Usage:

Description:

Options:

Examples:

## `runas`
Usage:

Description:

Options:

Examples:

## `save`
Usage:

Description:

Options:

Examples:

## `shell`
Usage: `shell [command] `

Description: Executes the given shell command. Output or error will be returned. On Linux, executes the command by calling `/bin/bash`. On Windows, executes the command by calling `cmd.exe`

Options:

Examples:

## `shutdown`
Usage: `shutdown`

Description: Shuts down the agent. Stops the agent process on the host. No further commands can be issued to the agent.

Options:

Examples:

## `sleep`
Usage:

Description:

Options:

Examples:
