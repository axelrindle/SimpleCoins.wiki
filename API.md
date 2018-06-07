The API is here to make it possible for you to include the coin system into your own plugins, like games or other stuff.
For example, you are making a pvp game and you want to give a player 10 Coins per kill. Then just include the plugin as a library and start coding.

## Including
I think you know how to include libraries into your project. 
If not, look here for help: (Google is your best friend)

* [Eclipse](http://stackoverflow.com/questions/3280353/how-to-import-a-jar-in-eclipse)
* [Netbeans](http://stackoverflow.com/questions/4879903/how-to-add-a-jar-in-netbeans)
* [IntelliJ IDEA](https://www.jetbrains.com/idea/help/configuring-module-dependencies-and-libraries.html)

## How to use
Everything you need is the class `CoinManager`.


For adding coins, write `CoinManager.addCoins({player}, {coins});`.

For removing coins, write `CoinManager.removeCoins({player}, {coins});`.
The amount must be less than the amount of coins the player has and greater than 0!

For setting the amount of coins, write `CoinManager.setCoins({player}, {coins});`.
The amount must be greater than 0!

For retrieving the amount of coins, write `CoinManager.getCoins({player});`.

## Examples
```java
public void onPlayerWin(Player p, Game game) {
  CoinManager.addCoins(p, 100);
}

public void onPlayerKill(Player killer, Player killed) {
  CoinManager.addCoins(killer, 10);
  CoinManager.removeCoins(killed, 2);
}
```