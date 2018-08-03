## ScreenFeatures调用说明
ScreenFeatures被封装成了一个类，如果想获取其中的某一层的具体属性，请使用
```python
from pysc2.lib import features
features.SCREEN_FEATURES.features_name.args_name
```
features_name:
```python
[   "height_map", "visibility_map", "creep", "power", "player_id",
    "player_relative", "unit_type", "selected", "unit_hit_points",
    "unit_hit_points_ratio", "unit_energy", "unit_energy_ratio", "unit_shields",
    "unit_shields_ratio", "unit_density", "unit_density_aa", "effects"]
```
含义见：[feature-layers](https://github.com/deepmind/pysc2/blob/master/docs/environment.md#feature-layers)       
args_name:
```pyton
[   "index", "name", "layer_set", "full_name", "scale," "type", "palette", "clip"]
```
## PySC2中相关代码
```python
# SCEEN_FEATURES
# 用 collections.namedtuple 自定义了一个集合类型ScreenFeatures
import collections,enum
import six
from pysc2.lib import colors

class FeatureType(enum.Enum):
  SCALAR = 1 # 向量
  CATEGORICAL = 2 # 类别

class ScreenFeatures(collections.namedtuple("ScreenFeatures", [
    "height_map", "visibility_map", "creep", "power", "player_id",
    "player_relative", "unit_type", "selected", "unit_hit_points",
    "unit_hit_points_ratio", "unit_energy", "unit_energy_ratio", "unit_shields",
    "unit_shields_ratio", "unit_density", "unit_density_aa", "effects"])):
  """The set of screen feature layers."""
  __slots__ = ()

  def __new__(cls, **kwargs):
    feats = {}
    for name, (scale, type_, palette, clip) in six.iteritems(kwargs):
        feats[name] = Feature(
             index=ScreenFeatures._fields.index(name),
             name=name,
             layer_set="renders",
             full_name="screen " + name,
             scale=scale,
             type=type_,
             palette=palette(scale) if callable(palette) else palette,
             clip=clip)

SCREEN_FEATURES = ScreenFeatures(
    height_map=(256, FeatureType.SCALAR, colors.winter, False),
    visibility_map=(4, FeatureType.CATEGORICAL,
                    colors.VISIBILITY_PALETTE, False),
    creep=(2, FeatureType.CATEGORICAL, colors.CREEP_PALETTE, False),
    power=(2, FeatureType.CATEGORICAL, colors.POWER_PALETTE, False),
    player_id=(17, FeatureType.CATEGORICAL,
               colors.PLAYER_ABSOLUTE_PALETTE, False),
    player_relative=(5, FeatureType.CATEGORICAL,
                     colors.PLAYER_RELATIVE_PALETTE, False),
    unit_type=(1850, FeatureType.CATEGORICAL, colors.unit_type, False),
    selected=(2, FeatureType.CATEGORICAL, colors.SELECTED_PALETTE, False),
    unit_hit_points=(1600, FeatureType.SCALAR, colors.hot, True),
    unit_hit_points_ratio=(256, FeatureType.SCALAR, colors.hot, False),
    unit_energy=(1000, FeatureType.SCALAR, colors.hot, True),
    unit_energy_ratio=(256, FeatureType.SCALAR, colors.hot, False),
    unit_shields=(1000, FeatureType.SCALAR, colors.hot, True),
    unit_shields_ratio=(256, FeatureType.SCALAR, colors.hot, False),
    unit_density=(16, FeatureType.SCALAR, colors.hot, True),
    unit_density_aa=(256, FeatureType.SCALAR, colors.hot, False),
    effects=(16, FeatureType.CATEGORICAL, colors.effects, False),
)


```