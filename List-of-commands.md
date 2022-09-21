### Player Commands
| Command       | Description       |
| ------------- | ------------------|
| game_ready    | Complete training |
| trs           | Reset training    | 

### Commands for the Administrator 
| Command       | Description |
| ------------- | ---------|
| scp_admin     | Show the admin menu |
| gm status     | Output a list of players in teams to the console |
| gm timers     | Output a list of timers to the console |
| ents getall   | Output a list of all entities in the repository to the console |

### Development commands (work only when the debug parameter is enabled)  
| Command                   | Description |
| --------------------------| ------------|
| getmypos                  | Output the current position to the console |
| getentsinbox              | Display a list of objects around the player in the chat |
| ents getall               | Output a list of object storage |
| player getall             | Display a list of all players |
| player {ID} inv getall    | Show the inventory of a specific player |
| player {ID} inv drop {ID} | Discard an item from the player's inventory |
| gm round end              | Forcibly end the round |
| gm round lock             | Block the round |
| gm round unlock           | Unlock the round |
| gm round status           | Round statistics |
| gm timers                 | List of active timers |
| gm se                     | Display a list of active status effects |
| debug voice mute          | Disable the option to player {1} hear the player {2} (player id) |
| debug voice unmute        | Installation to player {1} ability to hear the player {2} (player id) |
| debug getground           | Show the type of surface under the player |
| debug set body            | Set the body group |
| debug set skin            | Set Skin |
| debug flashlight          | Turn on/off the flashlight |
| debug nvgs                | Enable/disable NVD |