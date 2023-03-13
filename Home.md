# Game of Life Massive Multiplayer
A gamification system to test the implications of SOLID



# Synopsis:
To see what happens in a decentralized environment a game will be developed to see how data behaves when it is shared between pods.
In this case the analogy for data is a Game of Life grid designed by a player and a player score that can be added or revoked to groups of pods.






# SOLID implementation:
By the nature of a decentralized environment we need to test what happens when pods authorize or revoke access to their data.

## # Scores:
* Individual "keep score":
* * 	Only goes up, is an aggregate of the other scores:
* * 	Every time a field turns into your color: +1 point
* Individual "live score":
* * 	live score gets replenished daily with enough points for a player to start playing the game. 
* * 	All the points gained from individual score can be spent on making life:
* * 	Placing 1 square costs one point.
* * 	Making a life design available in the Life Library: three(*) times the cost of square grid used. - Subject to change, this is the money sink that will remove scorepoint from the game: In a context of an MMO there needs to be a mechanism to fight inflation. 

        



* Group score
* * 	Players can join a group, the group votes on the repartition of budget points.
* * 	Much like a player, the group has a keep score and a budget score



## Life Library:

## Group score:
## Color score



# Game Design


# SOLID implementation


# Reference
1. Game of Life Massive Multiplayer website: https://golmm.online/
1. The solid project: https://solidproject.org/
1. Game of life: https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life

