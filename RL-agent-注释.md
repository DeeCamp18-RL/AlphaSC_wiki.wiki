https://docs.google.com/document/d/17kZ1yN3AbfgdhFMTRxFJ4QJ1rTOROtgcD4kdKoHBL64/edit?usp=sharing

main.py
```python
def main():
   args = parser.parse_args()
   config = Config(args.sz, args.map, args.run_id)
   envs = EnvWrapper(make_envs(args), config)
   agent = A2CAgent(sess, fully_conv, config, args.restore, args.discount, args.lr, args.vf_coef, args.ent_coef, args.clip_grads)

   runner = Runner(envs, agent, args.steps)
   runner.run(args.updates, not args.test)

```

config.json
```json
{
    "feats":
    {
        "screen": ["visibility_map"], 
        "minimap": ["visibility_map", "camera"], 
        "non_spatial": ["player", "available_actions"]
    },

    "act_args": 
        ["screen", "minimap", "screen2", "queued", "control_group_act", "control_group_id", "select_point_act", "select_add", "select_unit_act", "select_unit_id", "select_worker", "build_queue_id", "unload_id"]
}
```

Config.py

```python
CAT = pysc2.lib.features.FeatureType.CATEGORICAL
DEFAULT_ARGS = dict("args name"= example:0)
NON_SPATIAL_FEATURES = dict("feature name" = example:(11,)) # name => dims

class Config:

    def __init__(sz, map):
        self.sz = sz # default = 32 ?
        self.map = map # default = "MoveToBeacon"
        return None

    def build(cfg_path):
        self.feats = 从json读入
        self.acts = pysc2.lib.acitons.FUNCTIONS
        self.act_args = 从json读入
        return None
    
    def map_id():
        return self.map + self.sz

    def full_id():
        is self.run_id == -1 ?
            return self.map + self.sz
        return self.map + self.sz + "/" + self.run_id

    # 与 action args 相关
    def policy_dims():
        list = [ (len(self.acts), 0) ]
        for arg in self.act_args:
            list.append( (获取该arg的最大size(对点获取0), 是否spectial) )
        return list

    # 与 feature 相关
    def screen_dims():
        # 返回一个列表，里面包含所有 SCREEN_FEATURE中启用的子属性的最大值，如果是分类，返回类别数目，如果是连续值，返回 1
        # 例如当前 SCREEN_FEATURE 只 启用了 visibility_map
        return [ 4 ]
    
    def minimap_dims():
        # 同screen_dims 返回minimap的
        return [ 4, 2]

    def non_spatial_dims():
        # 同screen_dims 但是通过预定义的变量NON_SPATIAL_FEATURES 返回
        return [ (11,), (524,)]



    # 获取大属性下所有子属性的范围
    def _dims(_type):
        list = []
        for i in range(_feats[_type]):
            if feature 是分类别的属性:
                list.append(i.scale)
            else:
                list.append(1)

    # 获取大属性下所有子属性
    def _feats(_type):
        example : screen_features
        feats = getattr(features, 'SCREEN_FEATURES')
        return [feats.f_name for f_name in self.feats.[screen_features]]
        example : return [feature.SCREEN_FEATURES["visibility_map"]]

    def preprocess(obs):
        
    def _preprocess(obs, _type):
        if _type in "non_spatial":
            list = []
            for ob in obs:
                list.append(_preprocess_non_spatial)
            return np.array(list)
        spatial = 

    def _preprocess_non_spatial(ob, _type):
        if _type == "available_actions":
            return [524的一维数组，可选的地方为1，其余地方为0]
        return ob[_type]
    
    def save():
        储存json

    def _load():
        加载json    

```


