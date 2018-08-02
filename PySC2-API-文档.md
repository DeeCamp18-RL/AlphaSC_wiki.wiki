## 类型说明
```python
action: 由actions.FunctionCall(id,[args])生成
env: 由sc2_env.SC2Env生成的环境，可以运行step([actions])等
obs: 由step([acgtions])生成的状态空间，包含 reward和 observation等
# 关于obs.observation的详细说明，请参考https://github.com/DeeCamp18-RL/AlphaSC_wiki/wiki/PySC2-observation%E6%96%87%E6%A1%A3
ScreenFeatures: 一个类，内含有
# 关于ScreenFeatures的详细说明，请参考https://github.com/DeeCamp18-RL/AlphaSC_wiki/wiki/PySC2-sceen_features-%E6%96%87%E6%A1%A3
```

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
env = sc2_env.SC2Env(**kwargs)
```
### sc2_env.SC2Env.save_replay(replay_dir)
return: None
description: 保存回放
### sc2_env.SC2Env.close()
return: None
description: 关闭
### sc2_env.SC2Env.step([actions])
return: obs    
description: 运行一步action
``` python
from pysc2.lib import actions
from pysc2.env import sc2_env
env = sc2_env.SC2Env(**kwargs)
obs = env.step(actions.FunctionCall(action_id, [aciton_args]))
reward = obs.reward # 由pySC2给出的reward
available_actions = obs.observation['available_actions']
```


## pysc2.lib
### actions.FUNCTIONS.action_name
return action的属性集合
description: 通过这个函数获取id和args相关信息
```python
from pysc2.lib import actions
_NO_OP = actions.FUNCTIONS.no_op.id
```
### actions.FunctionCall
return: action    
description: 根据action_id和action_args，产生一个action
```python
from pysc2.lib import actions
action = actions.FunctionCall(action_id, [aciton_args])
```
### features.SCREEN_FEATURES
return: ScreenFeatures
description: 读取特征层
