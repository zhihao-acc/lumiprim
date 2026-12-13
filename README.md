# LumiPrim

**LumiPrim: Predictive Aerial Ski Following with a Visual World Model**

LumiPrim predicts how different flight paths will change the view of a moving subject. The drone scores feasible paths by how well each keeps the subject visible and centered, flies a short segment, and replans from new images.

## Demonstrations

| Outdoor flight · e-bike tracking | Simulation · skiing and snowboarding |
| :--- | :--- |
| [![Onboard and external views of an e-bike rider crossing a campus plaza](media/real.gif)](https://raw.githubusercontent.com/zhihao-acc/lumiprim/main/media/real.mp4) | [![Ski and snowboard runs with the onboard view in the lower right](media/sim.gif)](https://raw.githubusercontent.com/zhihao-acc/lumiprim/main/media/sim.mp4) |
| [Full clip · 35 s · MP4](https://raw.githubusercontent.com/zhihao-acc/lumiprim/main/media/real.mp4) · 1× playback | [Full clip · 44 s · MP4](https://raw.githubusercontent.com/zhihao-acc/lumiprim/main/media/sim.mp4) · 2× playback |

**Outdoor flight.** The quadrotor runs LumiPrim onboard a Jetson Orin NX. The estimated rider speed on the straights was 5 m/s. The excerpt switches between the onboard and external cameras during one run. It ends on the long straight, before the final turn.

**Simulation.** The two runs show the external view alongside the camera view used for tracking. The camera and vehicle share the same simulated attitude, computed with a simplified flight model. These clips illustrate the method and are separate from the 80-mission evaluation.

## Method

For each candidate flight path, an action-conditioned world model predicts visual features over the next 1.6 seconds. A decoder estimates target visibility and image position at eight steps. The planner uses those estimates to rank the motion primitives.

The framework combines broad action coverage with corrective continuous-branch training. A visibility-weighted centering objective with an explicit target-loss penalty connects these predictions to motion selection.

## Status

The implementation and documentation are being prepared for release.
