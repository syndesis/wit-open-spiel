# Window in Time - Game Rules

## 1. Objective
The goal of the game is to be the first player to score **3 points**. Points are scored by returning Time Artifacts to a Gate.
This is a simplified version of the game implementing a few core mechanics.  In the future, more mechanics will be added once the
AI learns to play this version.

## 2. Game Board
- The game is played on a board with **4 Eras** (rows) and **5 Columns**.
- **Column 0** in every Era is a **Gate**. Gates are used for deploying and recalling agents.
- The rest of the board (columns 1-4) is where Artifacts can appear.

## 3. Core Concepts
### Players
- The game is for 2 players (Player 0 and Player 1).
- Players start with **0 agents** and **5 Ripple Cards**.

### Agents
- Each player can have a maximum of **3 agents** on the board at one time.
- Agents have **Fuel**, which starts at **200**. Most actions consume fuel. An agent cannot act if its fuel is 0 or less.
- Redeploying an agent via the `recall_agent` and `deploy_agent` actions is the only way to restore an agent's fuel.

### Artifacts
- There are **5 Time Artifacts** randomly placed on the board at the start of the game (never in a Gate column).
- An agent can carry only one artifact at a time.
- **Automatic Collection:** An agent automatically collects an artifact if it moves onto the artifact's tile.
- **Automatic Return:** An agent automatically returns an artifact, scoring 1 point, if it moves to a Gate tile (column 0) while carrying an artifact.

### Ripples
- Ripples are a special mechanic for refueling agents in the field.
- A player can have a maximum of **1 active ripple** on the board.

## 4. Game Flow & Turn Structure
The game proceeds in turns, with players alternating. A player's turn consists of two phases that happen in order:

1.  **Automatic Ripple Phase:** At the very start of your turn, if you have a Ripple on the board that was deployed on a previous turn, it automatically moves forward one Era. See section 6 for details on Ripple movement and effects. This phase is automatic and requires no input.
2.  **Action Phase:** After the Ripple Phase, you must choose one of the available Player Actions to perform.

The game ends under one of the following conditions:
- A player reaches **3 points**.
- A player has no agents with any fuel remaining.
- A player has no valid moves they can make on their turn.
- The game reaches the maximum of **200 turns**.

## 5. Player Actions
During your Action Phase, you must choose one of the following actions.

- **`deploy_agent {era}`**
  - **Effect:** Deploys a new agent with full fuel at the Gate (column 0) of the specified era.
  - **Conditions:**
    - You must have fewer than 3 agents currently on the board.

- **`move {agent_idx} {direction}`**
  - **Effect:** Moves the specified agent one tile `left` or `right`. This action also handles the automatic collection and returning of artifacts.
  - **Cost:** 1 Fuel.
  - **Conditions:**
    - The move must not take the agent off the board.

- **`recall_agent {agent_idx}`**
  - **Effect:** Returns an agent to your pool of undeployed agents. This allows it to be redeployed (at full fuel) to a different era on a future turn.
  - **Cost:** 0 Fuel.
  - **Conditions:**
    - The agent must be at a Gate (column 0).

- **`deploy_ripple {agent_idx}`**
  - **Effect:** Deploys a new Ripple at the specified agent's current location. The ripple will begin to move on your *next* turn.
  - **Cost:** 5 Fuel and 1 Ripple Card.
  - **Conditions:**
    - You must have at least 1 Ripple Card.
    - You cannot already have a Ripple on the board.

## 6. Ripple Mechanics
- Ripples move automatically at the start of their owner's turn (but not on the turn they are deployed).
- A ripple always moves one Era forward (e.g., from Era 1 to Era 2). It can
  be moved straight ahead, or diagonally forward to the left or right.
- A ripple is removed from the board if:
    - It moves past the last Era (Era 3).
    - It lands on a tile occupied by *any* agent.
- **Refueling:** If a ripple is removed because it landed on a tile occupied by an agent, that agent is refueled by **50 fuel** (up to the maximum of 200). If multiple agents are on the same tile, only the agent that arrived first receives the fuel.
  - **Caveat:** A ripple has no effect on any agent in the same Era in which it was originally deployed.
