Welcome to the 12-dimensional-chess wiki!

## Initial thoughts

I would like to make a 12-dimensional chess program for two reasons:

1. How does a 2D chess AI handle having extra dimensions to work with? What domain model assumptions are broken moving from 2D to 12D?
2. How would 12 dimensions best be presented to a user who only has a 2D computer/mobile screen? What user experience issues are there with always having a limited contemporaneous view of the game state?

## Starting point

Instead of rebuilding a chess AI from scratch, is it possible to refactor and extend Stockfish (or another advanced, open source chess engine) to work in 12 dimensions?