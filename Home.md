Welcome to the Catch_the_pokemon wiki!

![asd](https://cdn.bulbagarden.net/upload/7/7f/Ash_catches_a_Pok%C3%A9mon_JN.png)

**What is Catch the Pokémon?**

Catch the Pokémon is an algorithmic game, based on a directed weighted graph, 

**How is the game built?**

The game is set in a graph environment, the game can spawn random Pokémon's at any given location on the graph
meaning on one of the edges or nodes. The game has many levels, each level can contain a different amount of Pokémon's and agents.

What's the purpose of the game?
To get the highest score possible of course!  , How is it done? well that's a long story.
As said before each level spawns different amount of Pokémon's, and the purpose of the agents is to eat as many
Pokémon's as possible , note that the agents only move on the given graph and each Pokémon gives different amount of points!

![asd](https://i.ibb.co/SBVfsGT/game.png)

# What's next?

Now that we know the game and the rules, a creative solution must be planned in order to achieve the highest score possible.
So perform the minimum amount of moves required to eat all Pokémon's in the least amount time.
We control where to put the agents in the beginning, what's their next move and how many moves to make.

# Where to put the agents?

In order to best position the agents in the start , I have created a maximum priority queue with all the starting Pokémon's inside it.
The queue pulls the Pokémon with the highest value and positions the agent next to it.

# Where to move next?

I have created again a priority queue and inserted the Pokémon's in it. Each agent is number from 0-n-1 where n is the amount of agents.
I have sent agent 0 to the Pokémon with the maximum value divided by weight,  agent 1 to the second maximum and so forth..

# Keeping Scores

| Stage  | Score |
| ---- | ------|
| 0  | 115  |
| 1  | 297  |
| 2  | 79  |
| 3  | 630  |
| 4  | 224  |
| 5  | 504  |
| 6  | 79  |
| 7  | 125  |
| 8  | 39  |
| 9  | 137  |
| 10  | 49  |
| 11  | 815  |
| 12  | 52  |
| 13  | 269  |
| 14  | 130  |
| 15  | 196  |
| 16  | 136  |
| 17  | 495  |
| 18  | 40  |
| 19  | 259  |
| 20  | 140  |
| 21  | 200  |
| 22  | 129  |
| 23  | 443  |


