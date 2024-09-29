# ChatGames Placeholders Documentation

## Placeholders

### Overview

The following placeholders can be used in your plugin to display various statistics and information related to chat games.

#### Placeholders List

| Placeholder                     | Description                                         |
| ------------------------------- | --------------------------------------------------- |
| `%chatgames_points%`           | Shows the player's total points.                    |
| `%chatgames_top_<1-10>%`       | Displays the NAME ONLY of the top player (1 to 10).|
| `%chatgames_points_top_<1-10>%`| Displays the POINTS ONLY of the top player (1 to 10).|
| `%chatgames_personal_best%`    | Shows the player's best completion time.            |
| `%chatgames_fastest_<1-10>%`   | Displays the NAME ONLY of the fastest top player (1 to 10).|
| `%chatgames_fastest_time_<1-10>%` | Displays the TIME ONLY of the fastest top player (1 to 10).|
| `%chatgames_toggle%`           | Returns `true` or `false` indicating if the player has games toggled on or off. |
| `%chatgames_show_current_pos_top%` | Shows a player's current position in the points leaderboard. |
| `%chatgames_show_current_pos_fastest%` | Shows a player's current position in the fastest times leaderboard. |

---

## Example Usage

To get the name of the top 2 player, you can use the following placeholder:

%chatgames_top_2%


### Notes
- Ensure that the placeholders are properly integrated into your messages or configuration files to display the expected data.
- Placeholders can often be used in chat messages, GUI elements, or wherever you need to display dynamic game data.