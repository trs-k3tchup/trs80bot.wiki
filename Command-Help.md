### Legend
* `[]` required argument
* `()` optional argument
* `{}` unlimited multiple arguments, space in between each argument

if a single argument in `{}` needs to have a space, cover the argument in quotation marks

Example:

`poll [question] {choices}`

`poll question yes no maybe`

`poll question yes no "i don't know"`

***

### Info Commands

* info

Aliases: `info`, `bot`

Usage: `info`

Displays info on the bot.

***

### General Commands
* ping

Aliases: `ping`

Usage: `ping`

A simple testing command that displays the bot's latency.

* rand

Aliases: `rand`, `rng`

Usage: `rand [num1] [num2]`

Generates a random number between `num1` and `num2`.

* 8ball

Aliases: `8ball`

Usage: `8ball [question]`

Generates a random yes-or-no response.

* dm

Aliases: `dm`, `pm`, `msg`

Usage: `dm [user] [message]`

Sends a direct message to the targeted user through the bot. Will not work if the user has their DMs closed.

* rate

Aliases: `rate`

Usage: `rate [thing]`

Generates a random #/10 rating.

* quickpoll

Aliases: `quickpoll`, `qpoll`

Usage: `quickpoll [question]`

Creates a simple yes-or-no poll.

* flip

Aliases: `flip`, `cf`

Usage: `flip`

Generates a heads-or-tails response.

* clapify

Aliases: `clapify`, `clap`

Usage: `clapify [message]`

Replaces all spaces in `[message]` with the clap emoji.

* choose

Aliases: `choose`, `choice`

Usage: `choose {choices}`

Selects a random option from the given choices.

* impersonate

Aliases: `impersonate`, `copy`

Usage: `impersonate [user] [message]`

Impersonates the targeted user and makes them say the given message.

* howepic

Aliases: `howepic`, `epicrate`

Usage: `howepic`

Generates a random #/100 epicness rating.

* getemoji

Aliases: `getemoji`, `emoji`

Usage: `getemoji [emoji]`

Displays the name and ID of an emoji. This only works with custom emojis, not Discord's default emojis.

* time

Aliases: `time`, `date`

Usage: `time`

Displays the current GMT time.

* poll

Aliases: `poll`

Usage: `poll [question] {options}`

Creates a poll with the given question and choices. Up to 10 choices can be made.

***

### Moderation Commands

* clear

Aliases: `clear`, `purge`, `delete`

Usage: `clear [number]`

Deletes `[number]` amount of messages from the current channel, INCLUDING the `clear` command message.

* kick

Aliases: `kick`

Usage: `kick [user] (reason)`

Kicks a user from the server.

* ban

Aliases: `ban`, `block`

Usage: `ban [user] (reason)`

Bans a user from the server.

* unban

Aliases: `unban`, `unblock`

Usage: `unban [user]`

Unbans a banned user.