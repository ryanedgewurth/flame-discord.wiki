The booting process:
# Pre Run
1. The bot sets it's presence to idle.
2. The Bot First sends a log to the console
3. The bot sets it's presence to online.
# Determining Error Types
In the channel designated to "Logs" - the string set in the section: `DebugLogChannel: "X"` means that any error logs, or user logs will be stored there. This is reccommended to be set.
## Online Presence
This means the bot is functional and has not encountered any errors during the running process.
## Idle (Orange) Presence
The bot may have encountered an error but it is not fatal enough for it to crash. 
## Do Not Disturb (Red) Presence
The bot has encountered an error that is not syntax related, but will prevent the bot from functioning.
## Offline (Gray) Presence
The bot is not online or has encountered an syntax error which prevents the bot from running.