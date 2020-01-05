# Command Formatting
Each command follows a basic format, for example lets use clear as an example.

## Command Header
Each command starts off with a comment stating which command it is, for example 
`    # Clear`, in which would make finding the command syntax easier.

## Checking the Message
Unlike Many DISCORD.PY bots, we use a different method to search for commands, in detail:

`    if message.content.startswith('&clear'):`

The command starts of with `message.content.startswith` to search for the command, then `('&clear')` tells it what command it needs to execute.

## Getting Arguments
To get arguments for commands, I split the message into chunks using:

`args = message.content.split(" ")` (each parameter/argument being space separated)

Then I set an array/list item as a variable, for example:

`amount = args[1]`

This means I know what command I am using. Additional arguments are located in further indices of the array.