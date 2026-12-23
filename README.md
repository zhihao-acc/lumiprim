# LumiPrim

**LumiPrim: Predictive Aerial Following with a Visual World Model**

LumiPrim predicts how different flight paths will change the view of a moving subject. The drone scores feasible paths by how well each keeps the subject visible and centered, flies a short segment, and replans from new images.

## Demonstrations

We use simulated downhill skiing to study how camera motion affects visibility and framing. Snow provides a relatively uniform background, while sharp turns, uneven terrain and trees make it difficult to keep the skier in view. We can replay the same descent and vary only the drone’s motion. We also test LumiPrim on a quadrotor following an e-bike rider on campus.

| Outdoor flight | Simulation |
| :---: | :---: |
| ![Outdoor flight](media/real.gif) | ![Simulation](media/sim.gif) |
| [Full clip](https://raw.githubusercontent.com/zhihao-acc/lumiprim/main/media/real.mp4) | [Full clip](https://raw.githubusercontent.com/zhihao-acc/lumiprim/main/media/sim.mp4) |

## Method

For each candidate flight path, an action-conditioned world model predicts visual features over the next 1.6 seconds. A decoder estimates target visibility and image position at eight steps. The planner uses those estimates to rank the motion primitives.

The world model first learns how different actions change the view. In the second stage, it learns from alternative actions flown from the same state during simulated tracking.

We train the decoder on features extracted from recorded images. During planning, it must locate the target using features predicted by the world model. We therefore freeze the decoder in the second stage and backpropagate two losses through it to update only the world model.

- The **readout loss** compares the decoded visibility, foreground mask, center and log height of the target with the available labels in each future frame.
- The **ranking loss** compares two actions from the same initial state. We compute a tracking cost for each action from the predicted target states and again from the recorded labels. If one action has a lower recorded cost, the model should give it a lower cost by at least the same margin.

During flight, the planner penalizes predicted target loss and weights the centering error by visibility.
