# RL with `til_environment`

- [RL with `til_environment`](#rl-with-til_environment)
  - [Basics](#basics)
  - [Running the Environment](#running-the-environment)
  - [Use during training](#use-during-training)
    - [writing an env wrapper](#writing-an-env-wrapper)
    - [how to shape rewards](#how-to-shape-rewards)
    - [how to shape/persist observation](#how-to-shapepersist-observation)
  - [how to bundle into container for inference](#how-to-bundle-into-container-for-inference)

## Basics
You should be able to install the environment with `pip install -r requirements.txt` from the `til-25` repo.

Then, from within your code, you should be able to refer to the environment using:
```python
from til_environment import gridworld

env = gridworld.env()
```

The main `env` function accepts several arguments:
* `env_wrappers`: A list of wrappers to the environment.
* `render_mode`: One of `"human"`, `"rgb_array"`, or `None`. `"human"` renders the environment in a pygame window, `"rgb_array"` returns the environment as a RGB pixel array for recording video/gif of your environment, and `None` disables rendering (generally for training).
* `debug`: Whether to log additional debug information and show a debug panel when during rendering.
* `novice`: Enabling `novice` sets a fixed map layout, used by Novice teams throughout the competition. Advanced teams should not enable this argument, or your trained RL agent will likely be unable to generalize to the environments that will be thrown at you during the competition.
* `rewards_dict`: Mapping of reward names to values, useful for simple reward shaping.
* `window_size`: The size of the pygame render window, in pixels. Default is `768`, and likely doesn't need to be changed. 

## Running the Environment
The environment is built using [PettingZoo](https://pettingzoo.farama.org/), a popular Multi-Agent Reinforcement Learning (MARL) environment library. You can run the environment like this:

```python
from til_environment import gridworld

env = gridworld.env(
    render_mode="human",   # render the map
    debug=True,  # 
    novice=True,  # for novice teams, to fix the map
)
env.reset(seed=42)

for agent in env.agent_iter():
    observation, reward, termination, truncation, info = env.last()

    if termination or truncation:
        action = None
    else:
        # this is where you would insert your policy
        action = env.action_space(agent).sample()

    env.step(action)
env.close()
```

## Use during training
### writing an env wrapper
```python
import functools
from pettingzoo.utils.env import ActionType, AECEnv, AgentID, ObsType
from pettingzoo.utils.wrappers.base import BaseWrapper

class CustomWrapper(BaseWrapper[AgentID, ObsType, ActionType]):
    def __init__(
        self,
        env: AECEnv[AgentID, ObsType, ActionType],
    ):
        super().__init__(env)

    def reset(self, seed=None, options=None):
        super().reset(seed, options)

    def step(self, action: ActionType):
        super().step(action)

    def observe(self, agent: AgentID) -> ObsType | None:
        obs = super().observe(agent)
        return obs

    @functools.lru_cache(maxsize=None)
    def observation_space(self, agent):
        space = super().observation_space(agent)
        return space
```

### how to shape rewards
for easy/simple reward shaping, update the `rewards_dict` provided

for complex reward shaping, write a wrapper or write your own class/function to provide additional rewards based on behaviours/actions/state

### how to shape/persist observation
either write a wrapper and put your logic in there, or write your own class/function to properly format the provided environment

## how to bundle into container for inference
Put your trained model into the `rl` folder, add lines into your `Dockerfile` to bundle your model weights into the container.

Replicate your observation shaping / persistence logic into `rl/src/rl_manager.py`