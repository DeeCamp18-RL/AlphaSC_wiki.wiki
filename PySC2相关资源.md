### PySC2 StarCraft II Learning Environment pysc2 1.2 文档
https://github.com/DeeCamp18-RL/AlphaSC_wiki/tree/master/pysc2-1.2-docs

### PySC2 tutorial
[Tutorials for building a PySC2 bot](https://github.com/skjb/pysc2-tutorial)

### PySC2 observation文档
agent的reward函数接收一个obs（observation），这个observation是一个dictionary，
其中的字典项以及其shape见下述代码（pysc2-1.2\pysc2\lib\features.py），
shape为0的项表示长度可变，如available_actions就是一个可变长度的Tensor（当成数组就行）。
> {  
>     "screen": (len(SCREEN_FEATURES),  
>                 self._screen_size_px.y,  
>                 self._screen_size_px.x),  
>     "minimap": (len(MINIMAP_FEATURES),  
>                 self._minimap_size_px.y,  
>                 self._minimap_size_px.x),  
>     "player": (11,),  
>     "game_loop": (1,),  
>     "score_cumulative": (13,),  
>     "available_actions": (0,),  
>     "single_select": (0, 7),  # Actually only (n, 7) for n in (0, 1)  
>     "multi_select": (0, 7),  
>     "cargo": (0, 7),  
>     "cargo_slots_available": (1,),  
>     "build_queue": (0, 7),  
>     "control_groups": (10, 2),  
> }

每一项的具体内容为（根据pysc2-1.2\pysc2\lib\features.py里的transform_obs函数定义）：

### 如何编写PySC2
根据pysc2-1.2\pysc2\agents\base_agent.py，推测我们需要实现的方法有如下4个：
* __init__(self)
* setup(self, obs_spec, action_spec)
* reset(self)
* step(self, obs)

其中，自定agent至少要实现的是step，这个函数接收obs（对外界的observation, defined in pysc2.lib.features），
返回一个Action.
[ref link](https://chatbotslife.com/building-a-basic-pysc2-agent-b109cde1477c)