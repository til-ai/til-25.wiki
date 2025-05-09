This page introduces the basics of using the `til_environment` package to run your RL models.

- [Setup](#setup)
- [Usage](#usage)
- [Running the environment](#running-the-environment)
- [Use during training](#use-during-training)
  - [Writing an environment wrapper](#writing-an-environment-wrapper)
  - [Reward shaping](#reward-shaping)
  - [Observation shaping and persistence](#observation-shaping-and-persistence)

## Setup

Navigate to the `til-25` repo and install `til_environment` with `pip install -r requirements.txt`.

## Usage

After installation, you should be able to access the RL environment as such:
```python
from til_environment import gridworld

env = gridworld.env()
```

The `gridworld.env()` method accepts the following arguments:
* `env_wrappers`: A list of wrappers to the environment.
* `render_mode`: One of `"human"`, `"rgb_array"`, or `None`.
  * `"human"` renders the environment in a pygame window.
  * `"rgb_array"` returns the environment as a RGB pixel array. Useful for recording videos of your agent's actions for debugging.
  * `None` disables rendering. Useful for training.
* `debug`: Whether to log additional debug information and show a debug panel during rendering.
* `novice`: If `True`, fixes the map layout to that used by Novice teams throughout the competition. Advanced teams should set this to `False`, because your trained RL agent is expected to generalize to maps not known to you ahead of time.
* `rewards_dict`: Mapping of reward names to values. Useful for simple reward shaping.
* `window_size`: The size of the pygame render window, in pixels. Defaults to `768`.

## Running the environment
The environment is built with [PettingZoo](https://pettingzoo.farama.org/), a popular multi-agent reinforcement learning (MARL) environment library. Run it as such:

```python
from til_environment import gridworld

env = gridworld.env(
    render_mode="human",  # Render the map
    debug=True,           # Enable debug mode
    novice=True,          # Use same map layout every time (for Novice teams only)
)
env.reset(seed=42)

for agent in env.agent_iter():
    observation, reward, termination, truncation, info = env.last()

    if termination or truncation:
        action = None
    else:
        # Insert your policy here
        action = env.action_space(agent).sample()

    env.step(action)

env.close()
```

## Use during training

### Writing an environment wrapper

Participants may wish to modify the observations received by their agent, or the function used to calculate its reward during training. This can be achieved by passing the default environment into a custom wrapper.

Custom wrappers can be created by inheriting from `BaseWrapper` as follows:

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

Wrap the environment using `env = CustomWrapper(env)`.

### Reward shaping

For simple reward shaping, update `env.rewards_dict`.

For complex reward shaping, write a wrapper or write your own class/function to provide additional rewards based on behaviours/actions/state.

### Observation shaping and persistence

Either write a wrapper and put your logic in there, or write your own class/function to properly format the provided environment. Remember to replicate your observation shaping/persistence logic in `rl/src/rl_manager.py` before building your container.
