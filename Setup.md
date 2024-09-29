# Setup

ChatGames is a plugin that you can use right after downloading without much to setup. It already comes with a significant amount of words and questions for the game to use by default, which you can leave or change as you like.

It is recommended that you give players the **chatgames.play** permission if you want them to use it to ensure they can play.


***


## Database

The database was intentionally made to work for people who do not know much about it and also for those who want to make changes to its settings. In the **config.yml** file you will find this section that manages the database usage:

```YAML
#Storage type, available: SQLite or MySQL
Storage: 'SQLite' #Here you will write your choice for the storage type you want to use

SQLite: #SQLite is a local file-oriented database option that needs no setup in this case
  Filename: 'chatgames-data' #If you wish to change the name of the database that is used as a local file .db file you can edit this

MySQL: #MySQL requires you have a working MySQL database that you can connect to using credentials
  host: 'localhost'
  port: '3306'
  user: 'root'
  password: 'password'
  database: ''
  connection-parameters: '?autoReconnect=true&useSSL=false&useUnicode=true&characterEncoding=UTF-8' #Additional connection parameters to connect
  Pool-Settings: 
    #These settings are linked to the Connection Pool that is used in the plugin
    #Do not touch if you don't know what you're changing. These settings change the connection parameters for the Connection Pool
    max-pool-size: 10
    min-idle: 10
    max-lifetime: 180000
    keep-alive-time: 60000
    time-out: 20000
```

It's a simple process, simply leave the settings as they are if you are not using MySQL and make sure the 'Storage' setting is set at 'SQLite'.

If you're using MySQL simply use your credentials in this part of the file.



***



## Task Settings

The following settings are important as they manage the conditions that have to be met in order for games to automatically start continously:

```YAML
#The minimum amount of players that have to be online in order for the chat event to start
min_players_online: 1

#The time it will take for a random game to be picked again.
#The value -1 will disable the task, this will disable the task COMPLETELY, with this in -1 you can't use randomDelay either
time_minutes: 25

#If this is enabled, everytime a game ends, it will create a random number from 'randomDelay.minimum' to the number in 'randomDelay.limit' as a delay for the next game
#Enabling this will ignore 'time_minutes' value unless it's -1 since there will be no task.
randomDelay:
  enable: false
  #Time unit, the other possible value is 'seconds', if you do change it, it's recommended to make the minimum higher than the 'timeToGuess_seconds' for a game
  timeUnit: 'minutes'
  minimum: 1
  limit: 25
```

They are mostly documented, but I will summarize:

The 'min-players-online' will check that at the time the game is supposed to start, there should be at least 1 person online (not using vanish, they are not counted). Games will not start if the amount specified of players are not connected.

The 'time-minutes' setting is the number of minutes that will be used as an interval between games, meaning that in this case games would begin every 25 minutes.

The 'randomDelay' section was created for those who wish to make games appear at random times, or if you want to use seconds as an interval. Enabling this will ignore time_minutes.



***


## Games

The game settings are pretty easy to understand, all you need to know is what you want to use them for. All games have the following settings in common:

```YAML
reaction:
  enable: true
  winners: 1

  case-sensitive: true
  #The time users will have to guess, solve, write, etc in seconds.
  timeToGuess_seconds: 20
  #__Leave the following 2 empty to disable them__
  titleMessage: '&b%selection%'
  subtitleMessage: '&aWrite'
```

As it reads, you can have the games enabled/disabled, and manage the amount of winners that the game should need to finish.

For the 'case-sensitive' section, it's only used to know if the game should accept answers that do not exactly match the answer (wrong capitalization). Sometimes it will say in comments to ignore the settings if it's a game like math that does not take this into account.

The messages below are just titles sent to the player each time the game starts. Leave the strings after the setting empty to disable them.

**There will be additional settings for some of the games, but they are self-explanatory and only relevant to manage the workings of each game**

**Races are very similar with the exception of the fact they only have 1 winner**

***


## Rewards

The rewards are something that you should definitely look into before deploying into your server as it manages what the player will receive upon winning games. There are things that need to change if you decided in the config.yml that you want 2 or more winners for a game:

Here is a pretty documented section of the **rewards.yml** file that should let you understand how it works:
```YAML
#The 1 is for the FIRST winner, IF YOU ADD MORE WINNERS IN THE config.yml AND WANT DIFFERENT REWARDS ADD THEIR SPOT (2:, etc)
unscramble: # The game that the settings are for
  rewards: # This is required after every game
    1: #This is the winner number, players who win if there are only 1 winners will get this
      reward_1: #This is the reward ID, and is used to enable multiple rewards within a winner's rewards
        minimum-players: 2 #Online players-based condition, reward can only be chosen if there are 2 or more players online
        chance: 50 #Optional setting to set the chance of this reward being chosen, the absence of this setting makes the reward be 100% given
        data: #This 'data' section is needed under every reward
          - '10.0%~ [consolecmd] give %player% diamond_block 3 has:test.permission'
          - '[consolecmd] give %player% iron_block 5'
      reward_2: #Another reward created within the same winner
        data:
          - '[consolecmd] give %player% iron_block 2'

unreverse:
  rewards:
    1:
      reward_1:
        data:
          - '[consolecmd] give %player% iron_block 5'
    2: #In this case, if your unreverse game had 2 winners in your setup of **config.yml**, you HAVE to set a reward for this spot as well to make it work
      reward_1:
        data:
          - '[consolecmd] give %player% iron_block 2'
```



***

## Words

In the **words.yml** file you will find a long list of words for each game with the following format:
```YAML
unscramble:
  Words:
    - 'Potion'
    - 'Beacon'
```

Just change words for the games if you wish to do so, the only time it becomes a bit more "complicated" is when setting up the trivia questions:
```YAML
trivia:
  data:
    1: #Question ID
      question: 'What year did Minecraft release?'
      answers:
        - '2011' 
        - '2009' #Supports multiple answers
    2:
      question: 'Who is the creator of Minecraft?'
      answers:
        - 'Notch'
```

For each question, it should have the question ID, a question and the 'answers' section as a list even if you have only 1 answer.


***


## Messages

All messages used are customizable and can be found within the **messages.yml** file.