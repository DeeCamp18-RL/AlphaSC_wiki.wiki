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

Config.py

```python
CAT = pysc2.lib.features.FeatureType.CATEGORICAL
DEFAULT_ARGS = dict("args name"= example:0)
NON_SPATIAL_FEATURES = dict("feature name" = example:(11,)) # name => dims

class Config:

   def __init__():
       return None


```


