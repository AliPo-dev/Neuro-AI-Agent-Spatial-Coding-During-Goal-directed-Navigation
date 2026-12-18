# Neuro-AI-Agent-Spatial-Coding-During-Goal-directed-Navigation
Training and Analysis code for a Neuro-AI agent with a VQ-VAE tokenizer and a CNN world model.

Code accompanying "One-step Sensory Prediction Improves Hippocampal-like Spatial Coding in a Neuro-AI Agent During Goal-directed Navigation" by Ali Pouresmaeil, Mohaddeseh Sadeghi, Mahmood Amiri1, Hebert Peremans1.

The project compares a recurrent agent that receives current observations
(Normal mode) with an agent that also receives expected observations
(Parallel mode) in a 5 × 5 maze.

## Setup

Create the Conda environment with `conda env create -f environment.yml`.
Open the notebooks using that environment's Jupyter kernel.

## Reproduce the paper figures

Open `Analysis_results.ipynb` and Load the trajectory_log file saved in output direcotry in Load Trajectory Log cell.
Run the cells for each listed experiment.

## Train from scratch

Open `Train_navigation.ipynb`. in "Train" cell, Set the condition, random seeds, 
output directory, and VQ-VAE model path then run all cells.
The VQ-VAE cell needs to run once to train and save the model, then specify the saved model
path in Train cell for further runs.
Set the analysis to True to record data for Analysis and reproducing figures. A trajectory_log file 
will be saved at the output directory.
