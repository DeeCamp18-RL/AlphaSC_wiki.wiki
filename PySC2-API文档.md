## pysc2.env

### environment.StepType.LAST
return: bool    
description: 游戏是否结束
```python
from pysc2.env.environment import StepType
hasEnded = StepType.LAST
```
### sc2_env.SC2Env
return: env    
description: 初始化创建
``` python
from pysc2.env import sc2_env
env = sc2_env.SC2Env(**self._kwargs)
```
### sc2_env.SC2Env.step([actions])
return: obs    
description: 运行一步action
``` python
from pysc2.lib import actions
from pysc2.env import sc2_env
env = sc2_env.SC2Env(**self._kwargs)
obs = env.step(actions.FunctionCall(action_id, [aciton_args]))
reward = obs.reward # 由pySC2给出的reward
available_actions = obs.observation['available_actions']
# 关于obs.observation的详细说明，请参考https://github.com/DeeCamp18-RL/AlphaSC_wiki/wiki/PySC2-observation%E6%96%87%E6%A1%A3
```

### 


## pysc2.lib

### actions.FunctionCall
return: action    
description: 根据action_id和action_args，产生一个action
```python
from pysc2.lib import actions
action = actions.FunctionCall(action_id, [aciton_args])
```