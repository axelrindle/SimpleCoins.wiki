## /sc
Permission: **simplecoins.main**

This is the main command, which displays a help site with all commands.

***

## /sc get
Permission: **simplecoins.get.self**

This returns the amount of coins **you** have.
If you type this for the first time, an account with 0 coins will be created for you.

***

## /sc get {player}
Permission: **simplecoins.get.other**

This returns the amount of coins **{player}** has.
If {player} types this for the first time, an account with 0 coins will be created for {player}.

***

## /sc add {player} {amount}
Permission: **simplecoins.add**

This add {amount} coins to {player}'s account.
If {player} is new, an account with 0 coins will be created for <player>.

***

## /sc remove {player} {amount}
Permission: **simplecoins.remove**

If {amount} is less than {player}'s current coins, {amount} coins will be removed from {player} account.
If {player} is new, the plugin will send an error message, that this player has no account.

***

## /sc set {player} {amount}
Permission: **simplecoins.set**

Sets the amount of coins in {player}'s account to {amount}.
Amount must be greater than or equals to 0.

***

## /sc reload
Permission: **simplecoins.reload**

Immediately reloads the main config and reinitialisates the database connection (if used). Otherwise the **database.yml** will be reloaded.