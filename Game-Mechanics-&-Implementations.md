## General

**Character Movement**  
The player is movable via the UP, DOWN, LEFT, and RIGHT arrow-keys or the W, A, S, and D keys. Patron movement within the inn will be conducted by implementing both a resource manager system as well as A* pathfinding. The purpose of the resource manager is to determine where a patron will go based on current availablity of a resource, as well as when he or she can go to said destination if the availability changes, such as waiting in line. The A* algorithm we utilized was developed by Paradox Notion, which served the purpose of determining the most optimal route for the patron to take upon being given a destination. 

## Patrons
**Patron Satisfaction**
The satisfaction of patrons will be represented as a boolean. This value will not change until the patron has successfully completed their request, such as eating or sleeping. Upon leaving the inn the value of the patron's satisfaction will be checked. If the patron remains unsatisfied upon leaving the inn the cash that the player would have earned will instead go to the opponent innkeeper. The amount of money that the opponent will get increases as the week progresses.  
 
## Spawning Patrons
Patrons will spawn into the inn based on a fixed timer. Throughout the course of the week, the timer will shorten increasing the rate at which patrons are spawned putting more pressure on the player. At the end of the day, patrons will cease spawning, with those that take longer for their tasks to be completed stopping earlier to ensure that the day won't end while patrons are in the middle of completing their tasks. 

## Inn
**Resource Availability**  
Resources such as beds, tables, and seats will be occupied by patrons as a day progresses. The availability of these resources will be represented by a boolean flag. The availability of a resource will be set to false upon being utilized by a patron. The resource will still remain unavailable after use, except for chairs in the main lobby or positions in the line. Once the player has tended to the resource, such as cleaning a table after use, it will then become available for another patron to use. 

**Line**  
Whenever all stools in the main lobby are in use, patrons who have not yet been attended to will form begin to form a line. This is done to avoid any potential race conditions when trying to utilizing a stool. Additionally, implementing a line allows for better utilization of space within the main lobby. 