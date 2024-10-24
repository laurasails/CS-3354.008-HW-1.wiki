## Abstract and Highlevel Usecases
UC1. User places a tower

TUCBW: The player selects a tower from clicking a buttom and taps on the map to place it.

TUCEW: The player can see the tower placed on the grid and its stats.
***

UC2. Player places an additional tower

TUCBW: The player selects an existing tower and clicks the "Upgrade" option.

TUCEW: The tower's stats are improved, and the player sees the updated information.
***

UC3. User views the score, progress, and money

TUCBW: The player clicks a button.

TUCEW: The player can view their score, wave progress, and remaining lives.

## Usecase text (Expanded) using the two-column format
### UC1. Player places a tower
| **TUCBW**: | The player selects a tower from pressing a button and taps on the grid to place it. |
|---|---|
| **Preconditions**: | The game is ongoing/starting, and the player has enough in-game money to place a tower. |
| **1.** | The player taps on button to buy the tower. |
| **2.** | The player taps on the desired location on the map to place the tower. |
| **3.** | The game verifies if the selected grid cell is valid for tower placement and is not on the path. |
| **4.** | If valid, the tower is placed on the grid, and the player can see the tower. |
| **Postconditions**: | The tower is now part of the player's defense setup on the grid. |

***
### UC2. The player adds an additional tower
| **TUCBW**: | The player places another tower |
|---|---|
| **Preconditions**: | The player must have enough money to buy another one & must not be right on top of a pre-existing one. |
| **1.** | The player selects a location that is applicable for it to be placed. |
| **2.** | The game checks if the player has enough money to add another tower. |
| **3.** | If sufficient currency is available, it adds another one. |
| **Postconditions**: | There is another tower on the map. |

***
### UC3. Player views the score and progress
| **TUCBW**: | The player clicks a button. |
|---|---|
| **Preconditions**: | The game is ongoing; the player has made at least one move and is still alive. |
| **1.** | The player accesses the game interface during gameplay. |
| **2.** | The player clicks the button on the interface. |
| **3.** | The game displays the score tracker overlay, showing the current score. |
| **4.** | The player can see the number of waves completed and the remaining lives. |
| **Postconditions**: | The player has an updated view of their game performance and progress. |

## Usecase Diagram

![TD_Game drawio](https://github.com/user-attachments/assets/756f9c51-9a1a-4349-86b0-17f4b934e409)
