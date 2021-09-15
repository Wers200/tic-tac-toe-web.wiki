# Neural network
This article explains how does neural network work in this project and how to change and use it.

## Training
To train the neural network you just need to click the "Train AI" button and enter how much games you want NN to play.

If you want to change how does NN train, you need to go to the `trainai.worker.ts` file.

In the `trainai.worker.ts` you will find the learning algorithm and DQNAgent setup. You musnt't edit `env`, but you can edit `spec`. Also the main point in learning is rewarding, so you would better not change anything apart from `spec` and rewarding system in this file.
## Using
To use the neural network you just need to use `doAnAIMove(gameTable: number[])` function (in `index.tsx`).

Function arguments:
- `gameTable` - the current Tic-Tac-Toe board state with the fixed length of 9.
## Saving
The neural network is stored inside `localStorage` with token `agent`. When the neural network is resetted, in `localStorage` it becomes `null`.