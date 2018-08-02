### PySC2 StarCraft II Learning Environment pysc2 1.2 文档
https://github.com/DeeCamp18-RL/AlphaSC_wiki/tree/master/pysc2-1.2-docs

### PySC2 tutorial
[Tutorials for building a PySC2 bot](https://github.com/skjb/pysc2-tutorial)  
[迈向通用人工智能：星际争霸2人工智能研究环境SC2LE完全入门指南](https://zhuanlan.zhihu.com/p/28434323)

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
* screen: screen的各层，具体见文档environment.md
* minimap: minimap的各层，具体见文档environment.md
* game_loop: 
    * out["game_loop"] = np.array([obs.game_loop], dtype=np.int32)
    * 具体什么含义我也不知道
* score_cumulative: 长度为13的数组，表示累计的分数，可以以其变化量来计算reward，按照顺序每个维度的含义为
    1. 累积分数
    1. idle_production_time
    2. idle_worker_time
    3. total_value_units
    4. total_value_structures
    5. killed_value_units
    6. killed_value_structures
    7. collected_minerals
    8. collected_vespene
    9. collection_rate_minerals
    10. collection_rate_vespene
    11. spent_minerals
    12. spent_vespene
* player: 11维Tensor，给定player的相关信息
    1. player_id
    1. minerals：矿物储量
    2. vespene：气储量
    3. food used (otherwise known as supply)：当前人口
    4. food cap：人口上限
    5. food used by army：战斗人口
    6. food used by workers：农民人口
    7. idle worker count：空闲农民数量
    8. army count：军队数量（这里跟人口不一样，因为例如神族一个龙骑占2人口）
    9. warp gate count (for protoss)：P的传送门数量
    10. larva count (for zerg)：Z的幼虫数量
* control_groups：(10,2)维Tensor
    * (10,2)中的那个2维含义分别是leader_unit_type和单位数量
* single_select: 选中的单个单位的信息，(1, 7)维Tensor，仅当只选中一个单位时有效
    1. 单位种类
    1. player_relative
    2. 生命值
    3. 护盾值
    4. 能量值
    5. transport_slots_taken
    6. 建造进度，离散值，0到100之间
* multi_select: 选中的多个单位的信息，是以single_select中所说的数组为元素的数组。
* cargo: 选中运输船时有效，运输船运输的多个单位的信息，格式和multi_select一样。
* cargo_slots_available: 选中运输船时有效，运输船剩余的槽位数量
* build_queue: 选中生产建筑（production）且有建造队列时有效，建造队列中的单位信息格式和multi_select一样。
* available_actions: 当前可以执行的行为，不定长数组，可能出现的项见行为的清单（pysc2-1.2\pysc2\lib\actions.py中的"FUNCTIONS = Functions"代码后面跟的东西）。

### 如何编写PySC2
根据pysc2-1.2\pysc2\agents\base_agent.py，推测我们需要实现的方法有如下4个：
* `__init__(self)`
* `setup(self, obs_spec, action_spec)`
* `reset(self)`
* `step(self, obs)`

其中，自定agent至少要实现的是step，这个函数接收obs（对外界的observation, defined in pysc2.lib.features），
返回一个Action.
[ref link](https://chatbotslife.com/building-a-basic-pysc2-agent-b109cde1477c)