## General

**Character Movement**  
The player is movable via the UP, DOWN, LEFT, and RIGHT arrow-keys or the W, A, S, and D keys. Patron movement within the inn will be conducted by implementing both a resource manager system as well as A* pathfinding. The purpose of the resource manager is to determine where a patron will go based on current availablity of a resource, as well as when he or she can go to said destination if the availability changes, such as waiting in line. The A* algorithm we utilized was developed by Paradox Notion, which served the purpose of determining the most optimal route for the patron to take upon being given a destination. 

## Patrons
**Patron Satisfaction**
The satisfaction of patrons will be represented as a boolean. This value will not change until the patron has successfully completed their request, such as eating or sleeping. Upon leaving the inn the value of the patrons satisfaction will be checked. If the patron remains unsatisfied upon leaving the inn the cash that the player would have earned will instead go to the other inn keeper. 
 
**Patron Spawning**  
Throughout each day in Inn Keeper a set amount of patrons will spawn. Upon being spawned said patron will have a specific request that must be satisfied such as eating or sleeping. As the player progresses through the week the number of patrons that spawn each day will begin to increase as time interval between each patron spawn decreases. Lastly, as the week progresses the amount that the interval decreases from day to day will also decrease.  

## Inn
**Resource Availability**  
Resources such as beds, tables, and seats will be occupied by patrons as a day progresses. The availability of these resources will be represented by a boolean flag. The availability of a resource will be set to false upon being utilized by a patron. The resource will still remain unavailable after use, except for chairs in the main lobby or positions in the line. Once the player has tended to the resource, such as cleaning a table after use, it will then become available for another patron to use. 

**Line**  
Whenever all stools in the main lobby are in use, patrons who have not yet been attended to will form begin to form a line. This is done to avoid any potential race conditions when trying to utilizing a stool. Additionally, implementing a line allows for better utilization of space within the main lobby. 