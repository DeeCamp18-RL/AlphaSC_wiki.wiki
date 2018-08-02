### PySC2 StarCraft II Learning Environment pysc2 1.2 文档
https://github.com/DeeCamp18-RL/AlphaSC_wiki/tree/master/pysc2-1.2-docs

### PySC2 tutorial
[Tutorials for building a PySC2 bot](https://github.com/skjb/pysc2-tutorial)  
[迈向通用人工智能：星际争霸2人工智能研究环境SC2LE完全入门指南](https://zhuanlan.zhihu.com/p/28434323)


### 如何编写PySC2
根据pysc2-1.2\pysc2\agents\base_agent.py，推测我们需要实现的方法有如下4个：
* `__init__(self)`
* `setup(self, obs_spec, action_spec)`
* `reset(self)`
* `step(self, obs)`

其中，自定agent至少要实现的是step，这个函数接收obs（对外界的observation, defined in pysc2.lib.features），
返回一个Action.
[ref link](https://chatbotslife.com/building-a-basic-pysc2-agent-b109cde1477c)