## pysc2.env

### environment.StepType
LAST bool值，游戏是否结束
```python
from pysc2.env.environment import StepType
hasEnded = StepType.LAST
```

### sc2_env.SC2Env
初始化创建
``` python
from pysc2.env import sc2_env
env = sc2_env.SC2Env(**self._kwargs)
```
action调用
```
env.step(actions.FunctionCall(action_id, [aciton_args]))  
```

## pysc2.lib

### actions.FunctionCall
```python
from pysc2.lib import actions
obs = actions.FunctionCall(action_id, [aciton_args])[0]
reward = obs.reward # 由pySC2给出的reward
available_actions = obs.observation['available_actions']
# 关于obs.observation的详细说明，请参考https://github.com/DeeCamp18-RL/AlphaSC_wiki/wiki/PySC2%E7%9B%B8%E5%85%B3%E8%B5%84%E6%BA%90
```