# ChatGames API Documentation

## Events

### ChatGamesStartEvent

This event is fired when a chat game starts.

#### Methods:

- **`hasAnswer()`**: 
  - **Returns**: `BOOLEAN` 
  - **Description**: Indicates if the game has a valid answer. (Note: Races do not have an answer.)

- **`getAnswer()`**: 
  - **Returns**: `STRING` 
  - **Description**: Retrieves the answer for the game.

- **`getType()`**: 
  - **Returns**: `GameType` 
  - **Description**: Gets the type of game that is starting.

---

### ChatGamesEndEvent

This event is fired when a chat game ends.

#### Methods:

- **`hasWinner()`**: 
  - **Returns**: `BOOLEAN` 
  - **Description**: Indicates if the game has any winners.

- **`getWinners()`**: 
  - **Returns**: `List<Player>` 
  - **Description**: Retrieves a list of the winners, if any.

- **`getType()`**: 
  - **Returns**: `GameType` 
  - **Description**: Gets the type of game that is ending.

- **`hasAnswer()`**: 
  - **Returns**: `BOOLEAN` 
  - **Description**: Indicates if the game has a valid answer. (Note: Races do not have an answer.)

- **`getAnswer()`**: 
  - **Returns**: `STRING` 
  - **Description**: Retrieves the answer, if available.

- **`getTime(Player player)`**: 
  - **Returns**: `DOUBLE` 
  - **Description**: Gets the time it took for the specified player to complete the game.

---

## Example Code

Here are examples of how to use the events in your code:

```java
@EventHandler
public void onChatGameEnd(ChatGamesEndEvent e) {
    if (e.getType() == GameType.FILLOUT) {
        List<Player> winners = e.getWinners();
        for (Player p : winners) {
            p.sendMessage("You won!");
        }
    }
}

@EventHandler
public void onChatGameStart(ChatGamesStartEvent e) {
    if (e.getType() == GameType.FILLOUT) {
        Bukkit.broadcastMessage("The answer was: " + e.getAnswer() + "!");
    }
}