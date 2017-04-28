## General

**Character Movement**  
The player is movable via the UP, DOWN, LEFT, and RIGHT arrow-keys or the W, A, S, and D keys. Patron movement within the inn will be conducted by determining optimal traversal routes via an A* algorithm. In order to simplify the complexity of the algorithm, in-game characters will not be considered impassable during movement. By doing this, the need to alter a route in order to avoid character collision will be removed. 

## Patrons
**Patron Satisfaction**
The satisfaction of patrons will be represented as a boolean. This value will not change until the patron has successfully completed their request, such as eating or sleeping. Upon leaving the inn the value of the patrons satisfaction will be checked. If the patron remains unsatisfied upon leaving the inn the cash that the player would have earned will instead go to the other inn keeper. 
 
**Patron Spawning**  
Spawning a patron will occur in the main lobby. A patron will have a specific request that must be satisfied such as eating, sleeping or questing. The number of patrons that spawn each day will be a fixed value that increases from day to day. The number of patrons that spawn with a specific type of request will be calculated by a percentage of the total number of patrons that will appear in the day. 
  
**Patron Spawn Rate**  
In order to allow for a more dynamic feel of gameplay the rate at which patrons spawn will vary throughout the 3-min day span. Calculating the rate to spawn the patrons will be done using a normalized curve with offset to shift the time in which a spike can occur. 

## Inn
**Resource Availability**  
Resources such as beds, tables, and seats will be occupied by patrons as a day progresses. The availability of these resources will be represented by a boolean flag. The availability of a resource will be set to false upon being utilized by a patron. The resource will still remain unavailable after use, except for chairs in the main lobby. Once the player has tended to the resource, such as cleaning a table after use, it will then become available for another patron to use. 