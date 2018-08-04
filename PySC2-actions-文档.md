### 所有的Action的列表：
https://github.com/DeeCamp18-RL/AlphaSC_wiki/blob/master/pysc2-1.2-docs/Action_List.txt  
List中每一行的解读方式：  
`<function id>/<function name>(<type id>/<type name> [<value size>, *]; *)`   
例如：
* `1/move_camera (1/minimap [64, 64])` 为move_camera(id 1)（移动镜头）, 它接受一个名为minimap(id 1)的参数，这个参数为两个int，都在[0, 64)范围内，分别表示在minimap上的坐标.
* `331/Move_screen (3/queued [2]; 0/screen [84, 84])`为move_screen(id 331) （移动屏幕），它接收两个参数，分别是: 名为queued(id 3) 的布尔值（说明这个操作是该立刻发生还是在上一个操作结束后进行）；和名为screen(id 0)的参数，为两个在[0, 84)范围内的int，表示在屏幕上的一个pixel.

### 获取特定Action对象的方法
* 确保在代码开头已经包含了`from pysc2.lib import actions`
* 确定Action的名称，如`select_idle_worker`
* 获取该Action的id：`actions.FUNCTIONS.[action name].id`（将其中的[action name]替换为上一步的Action名称，如`actions.FUNCTIONS.select_idle_worker.id`）
* 获取对应的Action：`actions.FunctionCall([action id], [args, ])`（将其中的[action id]替换为上一步的Action的id，[args,]替换为这个Action需要的参数组成的list，如`actions.FunctionCall(actions.FUNCTIONS.Rally_Units_minimap.id, [_NOT_QUEUED, [29, 46]])`）
* 注意若一个Action需要多个参数，那么这些参数应当被封装到一个list中（即用`[` `]`括起来一起作为FunctionCall的第二个参数传入）

### 相关代码
[actions.py](https://github.com/deepmind/pysc2/blob/master/pysc2/lib/actions.py#L204)
```python
# The list of known types.
TYPES = Arguments.types(
    screen=ArgumentType.point(),
    minimap=ArgumentType.point(),
    screen2=ArgumentType.point(),
    queued=ArgumentType.enum(QUEUED_OPTIONS, Queued),
    control_group_act=ArgumentType.enum(
        CONTROL_GROUP_ACT_OPTIONS, ControlGroupAct),
    control_group_id=ArgumentType.scalar(10),
    select_point_act=ArgumentType.enum(
        SELECT_POINT_ACT_OPTIONS, SelectPointAct),
    select_add=ArgumentType.enum(SELECT_ADD_OPTIONS, SelectAdd),
    select_unit_act=ArgumentType.enum(SELECT_UNIT_ACT_OPTIONS, SelectUnitAct),
    select_unit_id=ArgumentType.scalar(500),  # Depends on current selection.
    select_worker=ArgumentType.enum(SELECT_WORKER_OPTIONS, SelectWorker),
    build_queue_id=ArgumentType.scalar(10),  # Depends on current build queue.
    unload_id=ArgumentType.scalar(500),  # Depends on the current loaded units.
)
```
```python
class ArgumentType(collections.namedtuple(
    "ArgumentType", ["id", "name", "sizes", "fn", "values"])):
  """Represents a single argument type.
  Attributes:
    id: The argument id. This is unique.
    name: The name of the argument, also unique.
    sizes: The max+1 of each of the dimensions this argument takes.
    fn: The function to convert the list of integers into something more
        meaningful to be set in the protos to send to the game.
    values: An enum representing the values this argument type could hold. None
        if this isn't an enum argument type.
  """
  __slots__ = ()

  def __str__(self):
    return "%s/%s %s" % (self.id, self.name, list(self.sizes))

  @classmethod
  def enum(cls, options, values):
    """Create an ArgumentType where you choose one of a set of known values."""
    names, real = zip(*options)
    del names  # unused

    def factory(i, name):
      return cls(i, name, (len(real),), lambda a: real[a[0]], values)
    return factory

  @classmethod
  def scalar(cls, value):
    """Create an ArgumentType with a single scalar in range(value)."""
    return lambda i, name: cls(i, name, (value,), lambda a: a[0], None)

  @classmethod
  def point(cls):  # No range because it's unknown at this time.
    """Create an ArgumentType that is represented by a point.Point."""
    def factory(i, name):
      return cls(i, name, (0, 0), lambda a: point.Point(*a).floor(), None)
    return factory

  @classmethod
  def spec(cls, id_, name, sizes):
    """Create an ArgumentType to be used in ValidActions."""
    return cls(id_, name, sizes, None, None)
```