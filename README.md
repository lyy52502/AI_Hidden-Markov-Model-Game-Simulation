This R package implements a simulation of the “Where’s Croc?” game using Hidden Markov Models (HMM) and different control strategies (random or manual moves). The goal is to locate a hidden crocodile (Croc) in a park of 40 waterholes using sensor readings (salinity, phosphate, nitrogen) and probabilistic reasoning.

Features

Hidden Markov Model (HMM): Computes the probability distribution of Croc's location based on sensor readings and prior moves.

Control Functions:

randomWC: Makes random moves in the park.

manualWC: Allows manual moves via keyboard input.

Simulation and Testing:

runWheresCroc: Simulates the game turn by turn.

testWC: Runs multiple games to evaluate a strategy’s performance.

Visualization: Displays the park layout, positions of tourists, player, and optionally Croc.

Setup
Dependencies

R 4.0+

Base R packages (stats, graphics)

Installation

Simply source the R script:

source("wheresCroc.R")

Game Components
Waterholes and Edges

40 waterholes (points) with predefined X/Y coordinates.

Connections between waterholes (edges) define valid moves.

Sensor Readings

Croc has sensors returning salinity, phosphate, and nitrogen levels.

getProbs() generates mean and standard deviation for each waterhole.

getReadings(point, probs) returns simulated readings from a given waterhole.

HMM Functions

EmissionMatrix(readings, probs): Computes likelihood of Croc being at each waterhole given sensor readings.

UpdateAlpha(alpha_prev, edges, emission_matrix): Updates the probability of Croc’s position using transition probabilities.

HMM(alpha_pre, probs, readings, positions, edges, moveInfo): Core function to update belief about Croc's location each turn.

How to Play
Manual Play
runWheresCroc(makeMoves = manualWC, doPlot = TRUE, showCroc = FALSE)


Enter moves via keyboard (0 to search, or a neighboring waterhole number).

The goal is to find Croc in the minimum number of moves.

Random Strategy
runWheresCroc(makeMoves = randomWC)


Moves are selected randomly.

Testing Your Strategy
testWC(myFunction = yourHMMFunction, n = 500, seed = 21, verbose = 1)


Evaluates your strategy over multiple games.

Returns mean moves, standard deviation, and computation time.

Visualization

The park layout shows:

Blue points: waterholes

Orange: active tourists

Red: eaten tourists

Green: player

Optional red: Croc (if showCroc = TRUE)

Notes

HMM Approach: Avoid being in the same waterhole as Croc; update probability distributions using sensor data and previous moves.

Performance: Use mem to store reusable information for efficiency across multiple games.

Move Rules: Each turn, you may move to a neighboring waterhole or search your current waterhole.
