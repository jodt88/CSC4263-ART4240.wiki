## General

**Character Movement**  
The player is movable via the UP, DOWN, LEFT, and RIGHT arrow-keys or the W, A, S, and D keys. Patron movement within the inn will be conducted by determining optimal traversal routes via an A* algorithm. In order to simplify the complexity of the algorithm, in-game characters will not be considered impassable during movement. By doing this, the need to alter a route in order to avoid character collision will be removed. 

## Patrons
**Patron Satisfaction**
The satisfaction of patrons will be represented as a boolean. This value will not change until the patron has successfully completed their request, such as eating or sleeping. Upon leaving the inn the value of the patrons satisfaction will be checked. If the patron remains unsatisfied upon leaving the inn the cash that the player would have earned will instead go to the other inn keeper. 
 
**Patron Spawning**  
Spawning a patron will occur in the main lobby. A patron will have a specific request that must be satisfied such as eating or sleeping. The number of patrons that spawn each day will be a fixed value that increases from day to day. The number of patrons that spawn. 

**Patron Spawn Rate**  
The time between each patron spawn will decrease as the player progresses through the week. Additionally, the amount the time interval is shortened is increased further into the week. 

## Inn
**Resource Availability**  
Resources such as beds, tables, and seats will be occupied by patrons as a day progresses. The availability of these resources will be represented by a boolean flag. The availability of a resource will be set to false upon being utilized by a patron. The resource will still remain unavailable after use, except for chairs in the main lobby or positions in the line. Once the player has tended to the resource, such as cleaning a table after use, it will then become available for another patron to use. 

**Line**  
Whenever all stools in the main lobby are in use, patrons who have not yet been attended to will form begin to form a line. This is done to avoid any potential race conditions when trying to utilizing a stool. Additionally, implementing a line allows for better utilization of space within the main lobby. 