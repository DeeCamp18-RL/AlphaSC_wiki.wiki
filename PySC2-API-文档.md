<!-- TOC -->

- [类型说明](#类型说明)
- [pysc2.env](#pysc2env)
    - [environment.StepType.LAST](#environmentsteptypelast)
    - [sc2_env.SC2Env](#sc2_envsc2env)
    - [sc2_env.SC2Env.observation_spec()](#sc2_envsc2envobservation_spec)
    - [sc2_env.SC2Env.save_replay(replay_dir)](#sc2_envsc2envsave_replayreplay_dir)
    - [sc2_env.SC2Env.close()](#sc2_envsc2envclose)
    - [sc2_env.SC2Env.step([actions])](#sc2_envsc2envstepactions)
- [pysc2.lib](#pysc2lib)
    - [actions.FUNCTIONS.action_name](#actionsfunctionsaction_name)
    - [actions.FunctionCall](#actionsfunctioncall)
    - [features.SCREEN_FEATURES](#featuresscreen_features)

<!-- /TOC -->
## 类型说明
```python
action: 由actions.FunctionCall(id,[args])生成
env: 由sc2_env.SC2Env生成的环境，可以运行step([actions])等
obs: 由step([acgtions])生成的状态空间，包含 reward和 observation等
# 关于obs.observation的详细说明，请参考https://github.com/DeeCamp18-RL/AlphaSC_wiki/wiki/PySC2-observation%E6%96%87%E6%A1%A3
ScreenFeatures: 一个类，内含有
# 关于ScreenFeatures的详细说明，请参考https://github.com/DeeCamp18-RL/AlphaSC_wiki/wiki/PySC2-sceen_features-%E6%96%87%E6%A1%A3
obs_spec: 得到各种obs内容的描述
```

## pysc2.env
``` python
from pysc2.env import sc2_env
```
### environment.StepType.LAST
**return**: bool    
**description**:  游戏是否结束
```python
hasEnded = sc2_env.environment.StepType.LAST
```
### sc2_env.SC2Env
**return**: env     
**description** : 初始化创建
``` python
env = sc2_env.SC2Env(**kwargs)
```
### sc2_env.SC2Env.observation_spec()
**return**: obs_spec       
**description** : 得到obs的描述
```python
env = sc2_env.SC2Env(**kwargs)
screen_shape = (1, ) + env.observation_spec["screen"][1:]
```
### sc2_env.SC2Env.save_replay(replay_dir)
**return**: None     
**description** : 保存回放
### sc2_env.SC2Env.close()
**return**: None    
**description** : 关闭
### sc2_env.SC2Env.step([actions])
**return**: obs      
**description** : 运行一步action
``` python
from pysc2.lib import actions
env = sc2_env.SC2Env(**kwargs)
obs = env.step(actions.FunctionCall(action_id, [aciton_args]))
reward = obs.reward # 由pySC2给出的reward
available_actions = obs.observation['available_actions']
```


## pysc2.lib
```python
from pysc2.lib import actions,features
```
### actions.FUNCTIONS.action_name
**return**: action的属性集合     
**description** : 通过这个函数获取id和args相关信息
```python
_NO_OP = actions.FUNCTIONS.no_op.id
```
### actions.FunctionCall
**return**: action    
**description** : 根据action_id和action_args，产生一个action
```python
action = actions.FunctionCall(action_id, [aciton_args])
```
### features.SCREEN_FEATURES
**return**: ScreenFeatures    
**description** : 读取特征层
```python
_PLAYER_RELATIVE = features.SCREEN_FEATURES.player_relative.index
```
