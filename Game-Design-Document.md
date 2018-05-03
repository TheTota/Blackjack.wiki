# Blackjack Game Design Document
## The problem
* I want to try my luck
* I want to feel smart after making decision
* I miss “gamble/luck” games
* I want to learn and play Blackjack

## Concept & rules
* Two players game, two game modes :
  * _Play against a real player (eventually)_
  * Play against an AI
* One game = multiple rounds
* One round = consecutive turns (player1, player2, player1, player2…)
* The game uses classic playing cards
* Number cards have their normal value (3 heart = 3)
* Special cards have a value of 10 (jack, queen, king)
* Aces have a value of 1 or 10 which is up to the player
* The values of each cards drawn by the player add up to make a player value
* Both players get 2 random cards at the beginning of each round
* Each turn, players have 2 options :
  * Pick a random card (to try getting closer to 21)
  * End round
* If a player ends round, the other player gets as many turns as he wants until he decides to stop or get a value above 21
* If a player reaches 21, he instantly wins the round

The **goal** is to reach the closest player value to 21 and get the opponent to go over 21 and lose

First player to win X rounds wins the game

## Requirements

* Instructions for the Blackjack game
* A Blackjack game class
* Code to get random cards
* A map to assign values to cards
* Ascii art
* AI code
