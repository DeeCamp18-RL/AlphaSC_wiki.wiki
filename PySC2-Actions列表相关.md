### 所有的Action的列表：
https://github.com/DeeCamp18-RL/AlphaSC_wiki/blob/master/pysc2-1.2-docs/Action_List.py

### 获取特定Action对象的方法
* 确保在代码开头已经包含了`from pysc2.lib import actions`
* 确定Action的名称，如`select_idle_worker`
* 获取该Action的id：`actions.FUNCTIONS.[action name].id`（将其中的[action name]替换为上一步的Action名称，如`actions.FUNCTIONS.select_idle_worker.id`）
* 获取对应的Action：`actions.FunctionCall([action id], [args, ])`（将其中的[action id]替换为上一步的Action的id，[args,]替换为这个Action需要的参数组成的list，如`actions.FunctionCall(actions.FUNCTIONS.Rally_Units_minimap.id, [_NOT_QUEUED, [29, 46]])`）
