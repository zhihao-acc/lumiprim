# LumiPrim

**LumiPrim: Predictive Aerial Ski Following with a Visual World Model**

LumiPrim predicts how different flight paths will change the view of a moving subject. The drone scores feasible paths by how well each keeps the subject visible and centered, flies a short segment, and replans from new images.

## Demonstrations

| Outdoor flight | Simulation |
| :---: | :---: |
| ![Outdoor flight](media/real.gif) | ![Simulation](media/sim.gif) |
| [Full clip](https://raw.githubusercontent.com/zhihao-acc/lumiprim/main/media/real.mp4) | [Full clip](https://raw.githubusercontent.com/zhihao-acc/lumiprim/main/media/sim.mp4) |

## Method

For each candidate flight path, an action-conditioned world model predicts visual features over the next 1.6 seconds. A decoder estimates target visibility and image position at eight steps. The planner uses those estimates to rank the motion primitives.

The framework combines broad action coverage with corrective continuous-branch training. A visibility-weighted centering objective with an explicit target-loss penalty connects these predictions to motion selection.
