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
