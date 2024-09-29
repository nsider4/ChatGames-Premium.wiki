# Commands

The following are the up-to-date commands and permissions used for ChatGames

## General Commands

| Command                                  | Description                                               | Permission Needed                | Example Usage                         |
| ---------------------------------------- | --------------------------------------------------------- | -------------------------------- | ------------------------------------- |
| /chatgames top                           | Display the leaderboard for top points                    | chatgames.top                    | `/chatgames top`                      |
| /chatgames fastest                       | Display the leaderboard for fastest times                 | chatgames.fastesttop             | `/chatgames fastest`                  |
| /chatgames toggle                        | Toggle games on or off for the player                     | chatgames.toggle                 | `/chatgames toggle`                   |
| /chatgames togglesound                   | Toggle sound notifications for games                      | chatgames.togglesound            | `/chatgames togglesound`              |
| /chatgames toggleAll                     | Toggle all games for all players                          | chatgames.toggleAll              | `/chatgames toggleAll`                |
| /chatgames reload                        | Reload the plugin configuration                           | chatgames.reload                 | `/chatgames reload`                   |
| /chatgames remove (player)               | Remove a player from all game-related data                | chatgames.remove                 | `/chatgames remove playerName`        |
| /chatgames (race)                        | Start a race game                                         | chatgames.start.(race)           | `/chatgames raceName`                 |
| /chatgames (race) (type) (amount)        | Start a race game with a specific type and amount         | chatgames.start.(race)           | `/chatgames HUNT ZOMBIE 3`     |
| /chatgames +points (player) (amount)     | Add points to a player's total                            | chatgames.manage.points          | `/chatgames +points playerName 10`    |
| /chatgames -points (player) (amount)     | Subtract points from a player's total                     | chatgames.manage.points          | `/chatgames -points playerName 5`     |
| /chatgames setpoints (player) (amount)   | Set a player's points to a specific value                 | chatgames.manage.points          | `/chatgames setpoints playerName 100` |



***


## Specific Game Commands

| Command                                  | Description                                               | Permission Needed                | Example Usage                             |
| ---------------------------------------- | --------------------------------------------------------- | -------------------------------- | ----------------------------------------- |
| /chatgames variable                      | Start a variable game                                     | chatgames.start.variable         | `/chatgames variable`                     |
| /chatgames clickable                     | Start a clickable game                                    | chatgames.start.clickable        | `/chatgames clickable`                    |
| /chatgames reaction (word)               | Start a reaction game with a specified word               | chatgames.start.reaction         | `/chatgames reaction hello`               |
| /chatgames unscramble (word)             | Start an unscramble game with a specified word            | chatgames.start.unscramble       | `/chatgames unscramble scrambledWord`     |
| /chatgames unreverse (word)              | Start an unreverse game with a specified word             | chatgames.start.unreverse        | `/chatgames unreverse wordToReverse`      |
| /chatgames fillout (word)                | Start a fillout game with a specified word                | chatgames.start.fillout          | `/chatgames fillout fillThisOut`          |
| /chatgames random (length)               | Start a random word game with a specified length          | chatgames.start.random           | `/chatgames random 5`                     |
| /chatgames trivia (question_id)          | Start a trivia game with a specific question              | chatgames.start.trivia           | `/chatgames trivia 23`                   |
| /chatgames hoverable (word)              | Start a hoverable game with a specified word              | chatgames.start.hoverable        | `/chatgames hoverable hoverThisWord`      |
| /chatgames guess_the_number (number) (range-to-show) | Start a guess-the-number game with specified parameters   | chatgames.start.guess_the_number | `/chatgames guess_the_number 20 10`      |
| /chatgames math (operation)              | Start a math game with a specified operation              | chatgames.start.math             | `/chatgames math 3 + 5 * 2 - 4`                 |



***


## Permissions

| Permission              | Description                                           |
| ----------------------- | ----------------------------------------------------- |
| chatgames.top           | Access to see the top players in points               |
| chatgames.fastesttop     | Access to see the top players in fastest times        |
| chatgames.play          | Access to play games                       |
| chatgames.toggle        | Access to toggle games ON/OFF                         |
| chatgames.help          | Access to view help commands                          |
| chatgames.reload        | Access to reload the plugin configuration file        |
| chatgames.toggleAll     | Access to toggle all games ON/OFF                     |
| chatgames.remove        | Access to remove a player from the database           |