This page is a list of commands and their usage information.

Unless otherwise noted, all commands on this page are available in master branch.  Releases that introduce a given command will probably be noted when we have releases.

The commands are listed in no particular order.

There are three ways you can give a command to a Beancounter:
* In channel: Either using the fantasyString prefix (e.g., if the fantasyString is "?", you could give the "quit" command by saying "?quit" in the channel)
* In channel: Addressing the bot directly (e.g., if the Beancounter's nickname is PaulaBeancounter, you could give the "quit" command by saying "PaulaBeancounter: quit")
* In private message: Simply lead your message with the command (e.g., if the Beancounter's nickname is PaulaBeancounter, you would give the "quit" command by doing `/msg PaulaBeancounter quit`)

For the usage information, angle brackets are used to denote a choice between specific argument values (for example, `acl <grant|revoke>` means "type either 'acl grant' or 'acl revoke'"); brackets (`[]`) are used to denote free-form arguments; braces (`{}`) surround optional arguments (otherwise, arguments are required). No brackets surrounding a value means that you must enter that value verbatim.

Arguments to commands are space-delimited; however, in general, the final argument to any command may contain spaces.

## quit
* **Usage:** quit {[*quit message*]}
* **Permission needed:** quit
* **Implemented by:** org.lizardirc.beancounter.AdminListener

Disconnects the bot from the IRC network.  The *quit message*, if provided, is given to the IRC server as the quit message, otherwise the default of "Tear in salami" is used.

## nick
* **Usage:** nick [*nickname*]
* **Permission needed:** nick
* **Implemented by:** org.lizardirc.beancounter.AdminListener

Changes the bot's nickname to *nickname* immediately.

## join
* **Usage:** join [*channel*]
* **Permission needed:** join
* **Implemented by:** org.lizardirc.beancounter.AdminListener

Instructs the bot to join the channel *channel* immediately. The bot will message the channel, indicating who asked it to join.  The bot will remember the channel to be rejoined on next connect (unless it is kicked or parted from the channel).

## part
* **Usage:**
  * **In channel:** part {[*channel*] {[*part message*]}}
  * **In private message:** part [*channel*] {[*part message*]}
* **Permission needed:** part
* **Implemented by:** org.lizardirc.beancounter.AdminListener

Instructs the bot to part the channel *channel* immediately. If the command is given in a channel with no arguments, it will part the channel the command was given in. Note that if given in a channel, you still must specify the channel name always if you want the bot to part with a custom message. The part message will always indicate who instructed the bot to part the channel. The bot will forget the channel from the list of channels to be rejoined on next connect (also happens if the bot is kicked from the channel).

## say
* **Usage:**
  * **In channel:** say {[*channel*]} {[*message*]}
  * **In private message:** say [*user/channel*] {[*message*]}
* **Permission needed:** say
* **Implemented by:** org.lizardirc.beancounter.AdminListener

Instructs the bot to send the *message* to the given *user* or *channel*. If the command is given in a channel, the command may only target another channel, and if the first argument doesn't appear to be a valid channel name, the bot will target the channel the command was given in. If you wish to target a user directly (i.e., make the bot send a private message), you must give the command in a private message. When given in private message, the first argument (user or channel to target) is not optional.

## act
* **Usage:**
  * **In channel:** act {[*channel*]} {[*message*]}
  * **In private message:** act [*user/channel*] {[*message*]}
* **Permission needed:** say
* **Implemented by:** org.lizardirc.beancounter.AdminListener

Instructs the bot to act the *message* (analogous to the `/me` command in most IRC clients) to the given *user* or *channel*. If the command is given in a channel, the command may only target another channel, and if the first argument doesn't appear to be a valid channel name, the bot will target the channel the command was given in. If you wish to target a user directly (i.e., make the bot send a private action), you must give the command in a private message. When given in private message, the first argument (user or channel to target) is not optional.

## raw
* ***WARNING: DANGEROUS COMMAND - USE WITH CAUTION!***
* **Usage:** raw [*raw IRC line*]
* **Permission needed:** raw
* **Implemented by:** org.lizardirc.beancounter.AdminListener

Instructs the bot to pass the *raw IRC line* exactly as is to the IRC server. Proper usage of this command requires knowledge of the raw IRC protocol. Caution is advised; misuse of this command can cause undefined behavior in the bot.

## coin
* **Usage:** coin
* **Permission needed:** *(none)*
* **Implemented by:** org.lizardirc.beancounter.DiceListener

Flips a coin, and reports "heads" or "tails" back to the caller.

## dice / roll
* **Usage:** dice {{[*N*]d}[*X*]} {{[*N*]d}[*X*]} {...}
* **Aliases:** roll
* **Permission needed:** *(none)*
* **Implemented by:** org.lizardirc.beancounter.DiceListener

Rolls *N* *X*-sided dice and reports their sum back to the caller.  For clarity, you specify the number of dice to roll and how many sides the die have in the format *N*d*X*, where *X* is the number of sides the dice should have and *N* is how many dice with *X* sides you want to roll. You can leave off the "*N*d" and the bot will assume that you only want to roll one die, with *X* sides. You can chain multiple of these dice specs together.  If there are no arguments, the bot assumes 1d6 (i.e., roll 1 6-sided die). Here are some concrete examples:

* `dice 1d6` (default) - roll 1 6-sided die
* `dice 6` - roll 1 6-sided die
* `dice 1d20` - roll 1 20-sided die
* `dice 20` - roll 1 20-sided die
* `dice 5d15` - roll 5 15-sided dice
* `dice 3d20 5d7 6 3` - roll 3 20-sided dice, 5 7-sided dice, 1 6-sided die, and 1 3-sided die
* `dice 8d` - Invalid syntax

Note that if multiple dice are thrown, the bot will only report their total. If you want to see the result of each throw, immediately follow your dice command with the "more" command (see below).

## more
* **Usage:** more
* **Permission needed:** *(none)*
* **Implemented by:** org.lizardirc.beancounter.DiceListener

Shows more detail about the last time the dice command was used - i.e., shows the exact values that were rolled. Use with caution, as the bot might flood you out if you rolled a lot of dice!

## slap
* **Usage:** slap {[*user*]}
* **Permission needed:** *(none)*
* **Implemented by:** org.lizardirc.beancounter.SlapListener

Instructs the bot to viciously attack the given *user*. *user* must be present in the channel the command is given in; if you specify a user that doesn't exist (or give the command in a private message), the bot will slap you! The output of the slap command is always given in the channel it was called in; if called in private message, the response will be in a private message back to you. Authorized users can configure the slap command; see the "cfgslap" command below.

Example output: `* Beancounter defenestrates FastLizard4 with a large trout`

## cfgslap
* **Usage:**
  * cfgslap \<add|remove\> \<actions|modifiers|items|item_mods\> [*what*]
  * cfgslap list \<actions|modifiers|items|item_mods\>
* **Permission needed:** cfgslap
* **Implemented by:** org.lizardirc.beancounter.SlapListener

The cfgslap command allows an authorized user to modify the responses given by the slap command.

A slap consists of the following four elements: an action, a modifier, an item, and an item modifier. The bot is guaranteed to always randomly choose both an action and an item from the list; however, for modifiers and item modifiers, it may randomly choose one or choose not to include one.

The slap is constructed in the following format: Beancounter *action* *target* *modifier* with *item*

Furthermore, the item may contain format string elements for the item modifier: `%s` is replaced with the item modifier, and `%2$s` is replaced with "n" if the item modifier starts with a vowel (useful for "a"/"an"). Here are some example items that demonstrate this: "a%2$s %s minnow", "Donald Trump's %s combover".

"cfgslap add" adds the given *what* to the appropriate list (actions, modifiers, items, or item modifiers), while "cfgslap remove" removes the given *what* from the appropriate list (must be an exact match).  "cfgslap list" lists all items in the given list.

## roulette
* **Usage: In channel only:** roulette
* **Permission needed:** *(none)*
* **Implemented by:** org.lizardirc.beancounter.RouletteListener

Play a game of Russian Roulette with the bot. Beancounter hands you a gun; you pick it up, point it at your head, pull the trigger, and....

This command only works if given in a channel. If the bot has ops in the channel, it will kick you if you die. Either way, it reports back the result as a message too.

Beancounter has a variety of guns at its disposal; you can use the "reload" command (see below) to configure the gun. You can also use the "spin" command (see below) to instruct Beancounter to spin the barrel. Be advised, though, that spinning the barrel only delays the inevitable at best, and at worst....

Note that RouletteListener is per-channel; that is, the gun's state (number of bullets, number of chambers, chamber position, etc.) is remembered for each channel the bot is in individaully.

## reload
* **Usage: In channel only:** reload {[*bullets*] {[*chambers*]}}
* **Permission needed:** *(none)*
* **Implemented by:** org.lizardirc.beancounter.RouletteListener

Instructs Beancounter to empty then reload the gun for Russian Roulette. By default, Beancounter puts one bullet in a six-chamber gun; however, that can be changed by specifying the *bullets* and *chambers* arguments. Note that *bullets* must always be specified if you want to specify *chambers*, and that these values persist *for the channel* until the bot is restarted. That is to say, if in a channel you tell the bot to put six bullets in a 20-chamber gun ("reload 6 20") and then tell the bot to put 3 bullets in the gun ("reload 3"), it will still use a 20-chamber gun in response to "reload 3"; further, if after this you call "reload" with no arguments, it will once again put 3 bullets in a 20-chamber gun.

Note that RouletteListener is per-channel; that is, the gun's state (number of bullets, number of chambers, chamber position, etc.) is remembered for each channel the bot is in individaully.

## spin
* **Usage: In channel only:** spin
* **Permission needed:** *(none)*
* **Implemented by:** org.lizardirc.beancounter.RouletteListener

Beancounter spins the barrel in its Russian Roulette gun.  This may delay the inevitable, but it never prevents it.

Note that RouletteListener is per-channel; that is, the gun's state (number of bullets, number of chambers, chamber position, etc.) is remembered for each channel the bot is in individaully.

## poulette
* **Usage: In channel only:** poulette
* **Permission needed:** *(none)*
* **Implemented by:** org.lizardirc.beancounter.RouletteListener

You want to play Russian Roulette with Beancounter, but you're drunk, so you accidentally pick up a chicken instead of Beancounter's gun, and pluck a feather instead of pulling the trigger.

## myperms
* **Usage:** myperms
* **Permission needed:** *(none)*
* **Implemented by:** org.lizardirc.beancounter.security.BreadBasedAccessControl.BreadBasedAccessControlListener

Gets the list of permissions you have currently granted to you. The permissions returned by this command are the same permissions noted in this documentation by the "permission needed" lines.

## acl
### acl list
* **Usage:** acl list \<roles|permissions\> {available}
* **Permission needed:** *(none)*
* **Implemented by:** org.lizardirc.beancounter.security.BreadBasedAccessControl.BreadBasedAccessControlListener

If the second argument is "roles", lists the complete mapping of hostmask regexes to the roles they are granted, or if the "available" flag is specified as the third parameter, lists all available roles. If the second argument is "permissions", lists the complete mapping of roles to the permissions each role is granted, or if the "available" flag is specifieda s the third parameters, lists all permissions the bot has seen used (though note that this list is only populated during permissions checks, so it may not include all available permissions; this documentation is the definitive list of all available permissions).

Unlike the other acl subcommands, "acl list" requires no specicial permissions to run.

### acl grant/revoke/revokeall/delete
* **Usage:**
  * acl \<grant|revoke\> roles [*hostmask-regex*] [*role*]
  * acl \<grant|revoke\> permissions [*role*] [*permission*]
  * acl revokeAll roles [*role*]
  * acl revokeAll permissions [*permission*]
  * acl delete hostmask [*hostmask-regex*]
  * acl delete role [*role*]
* **Permission needed:** acl
* **Implemented by:** org.lizardirc.beancounter.security.BreadBasedAccessControl.BreadBasedAccessControlListener

(TODO: Long-form documentation for this)

## rehash
* **Usage:** rehash
* **Permission needed:** rehash
* **Implemented by:** org.lizardirc.beancounter.Listeners

Reloads all listeners. Usually only useful when debugging after hotswapping a classfile.

## seen
* **Usage:** seen [*nickname*]
* **Permission needed:** *(none)*
* **Implemented by:** org.lizardirc.beancounter.UserLastSeenListener.UserLastSeenCommandListener
* **Note: The commit that provides this command is still awaiting review and has not yet been merged.**

Queries the bot to ask when is the last time it saw *nickname* speak in a channel the bot tracks.  Tracked channels include all public channels (i.e., without the "secret" channel mode, usually +s, set) that haven't been explicitly untracked using the "cfgseen" command (see below).

## cfgseen
### cfgseen istracked
* **Usage: In channel only:** cfgseen istracked
* **Permission needed:** *(none)*
* **Implemented by:** org.lizardirc.beancounter.UserLastSeenListener.UserLastSeenCommandListener
* **Note: The commit that provides this command is still awaiting review and has not yet been merged.**

The "cfgseen istracked" command allows anyone to determine if the channel the command was issued in is tracked for the purposes of the "seen" command.  The command will tell you if the channel is listed on the "do not track" list, and/or if it is untracked because it is marked secret (usually channel mode +s).  Note that this command does not work in private messages, and will only tell you the status of the channel the command is given in; in this way, the bot protects secret/untracked channels from being exposed.

### cfgseen track/notrack/list
* **Usage:**
  * cfgseen \<track|notrack\> [*channel*]
  * cfgseen list
* **Permission needed:** cfgseen
* **Implemented by:** org.lizardirc.beancounter.UserLastSeenListener.UserLastSeenCommandListener
* **Note: The commit that provides this command is still awaiting review and has not yet been merged.**

These commands allow an authorized user to add ("cfgseen notrack") or remove ("cfgseen track") a channel from the "do not track" list for the "seen" command.  They also allow an authorized user to get the entire list of untracked channels.  The list action is limited to authorized users to protect the privacy of channels on the list; likewise, caution is advised when using these commands in a channel, but they may be used in a channel or in private message.  Note that the "cfgseen list" command will *not* list channels that are untracked because they are marked as secret (channel mode +s usually); it only lists channels added using the "cfgseen notrack" command.